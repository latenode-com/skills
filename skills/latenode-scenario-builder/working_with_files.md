---
name: working_with_files
description: Load when working with file inputs/outputs across nodes (webhook response, upload, JS node file paths, Gmail attachments, binary content paths).
---

### Working with Files

When configuring nodes that work with files (sending, uploading, attaching, returning, processing), follow these rules.

#### Binary files — path MUST end with a leaf field (CRITICAL)

For a binary file, never pass a parent object (`file`, `fileInfo`, `files`, `output`). The template **must contain and end with** one of:

| Leaf | What it is | Typical template |
|---|---|---|
| `content` | The file bytes (what you put in attach/upload/JS file inputs) | `{{$3.body.file.content}}` |
| `extension` | File extension | `{{$3.body.file.extension}}` |
| `filename` | File name including extension | `{{$3.body.file.filename}}` |

**Most of the time the path ends with `content`.** That is the value for attachment/upload fields.

Use `$` + the upstream node's **name** as `get_scenario` returns it (for example `{{$image_0.result.fileInfo.content}}`), or a canvas number (`{{$7.file.content}}`). Do not guess from `nodes[]` order. If you remove a producer, rewrite every downstream `...content` path (Gmail `attachments`, JS `data["{{$...}}"]`) to the live producer.

```text
{{$image_0.result.fileInfo.content}}
```

Do **not** write `{{$image_0.result.fileInfo}}` or `{{$3.result.fileInfo}}`. Those stop on a container. The engine does not treat that as a file.

##### Middle segments are node-specific — do not invent them

The path **before** `content` / `extension` / `filename` comes from **that node's actual output**. Copy it from the live output (or from `get_execution` / the data picker). Do not reuse a segment from another node type.

| Example path | Where it comes from |
|---|---|
| `{{$3.body.file.content}}` | **Usual** shape: `body.file.content` |
| `{{$3.result.fileInfo.content}}` | **This path is not universal.** Image Generation (`fileInfo`) is one node that happens to nest the file under `result.fileInfo`. Other nodes will not have `fileInfo`. |
| `{{$3.result.fileInfo.extension}}` | Same node: extension only |
| `{{$3.result.fileInfo.filename}}` | Same node: filename only |
| `{{$3.file.content}}` | A JavaScript node that returned `file: file("name.csv")`, no `result` wrapper |
| `{{$3.result.choices.[0].message.images.[0].content}}` | AI GPT Router / All Image Generation Models |
| `{{$3.result.file.content}}` | Telegram "download attachment" action |

If the output is an **array** of files, still end on `content` (or `extension` / `filename`), with an index:

```text
{{$3.body.files.[0].content}}
```

**Exception: a file uploaded to a webhook by a form** (`multipart/form-data`). There `content` is cut off, pass the whole object `{{$Hook.body.file}}`, both in node fields and in JS (`data["{{$Hook.body.file}}"]`). An upload of 100 bytes or less is rejected by the platform itself with `417 cant read multipart body: EOF`, so test with a larger file and tell the user. A file sent as the raw request body (`Content-Type: image/png`) reaches JavaScript as one base64 string in `body`.

Wrong:

```text
{{$3.result.file}}
{{$3.result.fileInfo}}
{{$image_0.result.fileInfo}}
```

Right (bytes):

```text
{{$3.body.file.content}}
{{$3.result.fileInfo.content}}
```

#### Gmail Send Email — `attachments`

`attachments` is `string_to_string` (key + value). This is not special-cased: the **value** is still a file **content** path.

- **Key** — filename including extension, e.g. `final-test-sunset.webp`
- **Value** — the binary content template, ending with `content`

```json
"attachments": {
  "final-test-sunset.webp": "{{$3.result.fileInfo.content}}"
}
```

The Gmail field description also allows a public file URL in the value; for a file produced earlier in the scenario, use the `content` leaf, not the parent object.

#### What a file object looks like in output

Live output may look like this (field names and nesting **vary by node**):

```json
{
  "filename": "9044275.png",
  "size": 3658,
  "content": "iVBORw0KGgoAAAANSUhEUgAAAYIAAAGCCAMAAADaJDS7AAAA1VBMVEUAAABgv69Yv69Yv69cv69cv6xdv61cv61dv61bv69cv61cv65dv61dv61cv6xdv61gv69dv61cv69gvw==",
  "headers": {
    "Content-Disposition": ["form-data; name=\"file\"; filename=\"9044275.png\""],
    "Content-Type": ["image/png"]
  },
  "extension": ".png",
  "mediatype": "image/png",
  "path": ""
}
```

Use `.content` / `.extension` / `.filename` on whatever object actually contains those keys. Do not pass the object itself into a file parameter.

#### Common use cases

1. **Returning a file in a Webhook Response** (`respond_to_webhook`):
   - Set appropriate headers (e.g., `Content-Type`, `Content-Disposition`).
   - **When setting headers** (Content-Type or any other header): first check if this header already exists with a different value. This ensures only one value per header exists (following the `string_to_string` atomic operation pattern).
   - In the body, use the **content** path, e.g. `{{$3.body.file.content}}`.

2. **Uploading or attaching a file** (Gmail, Drive, HTTP file fields, etc.):
   - Value = `{{$image_0....content}}` or `{{$7....content}}` (path ends with `content`).
   - If the target also needs a name, put `filename` in the filename/key field, not in the content value.

3. **Passing files between nodes**:
   - Same rule: destination file inputs get `content`, not the parent.

4. **JavaScript nodes (STRICT):** see "Reading an upstream file inside the JavaScript node" below.

#### Files in AI Agent tool nodes (IMPORTANT)

AI Agents cannot work with binary data. You cannot pass files between tools, and you cannot return a file produced inside a tool. AI Agents work only with text data. Even if a tool returns a text file as a file object (rather than a string), the AI Agent cannot consume it. Return text-file contents as a string and use them in your code if needed.

#### Reading an upstream file inside the JavaScript node

- **Only** a hardcoded accessor in the source, `data["{{$Node....content}}"]`. There is no CustomParams type for a file: a `...content` path as a parameter value breaks the node.
- The accessor returns a **path to a temporary file**, read it with `fs.readFileSync`. Do not decode the value itself with `Buffer.from(value, "latin1")`, that gives the bytes of the path. Checked on generated images, files returned by JavaScript and mail attachments.
- If the path is wrong the accessor returns the string `"null"`.
- To return a file: `fs.writeFileSync`, then `file(...)` / `files([...])` at the first level of the returned object.

```javascript
import fs from 'fs';

export default async function run({ data }) {
  // 1) Temporary file path from the upstream node: hardcoded, ends with content
  const path = data["{{$Download.result.file.content}}"];
  if (!path || path === "null") throw new Error("File not found, check the path in the real output");

  // 2) Read and change (example: add a "Processed" column to a CSV)
  const rows = fs.readFileSync(path).toString("utf8").split("\n").filter(r => r.trim() !== "");
  const result = rows.map((row, i) => i === 0 ? `${row.trim()},"Status"` : `${row.trim()},"Processed"`).join("\n");

  // 3) Write and return as a file output
  fs.writeFileSync("processed_data.csv", result);
  return { file: file("processed_data.csv") };
}
```

Do not write JavaScript only to send a file: Gmail, Drive, Telegram and HTTP nodes take the `content` path directly.
