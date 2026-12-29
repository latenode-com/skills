---
name: data_and_app_nodes
description: Load when a scenario reads or writes Google Sheets, uses a knowledge base (RAG) or global variables, or sends through Telegram or Google Calendar.
---

# Data and app nodes

Facts that the parameter descriptions do not mention. Get aliases and keys from `search_node_types` and the cascade in **[Dynamic Parameters](dynamic_params.md)**.

## Google Sheets

**Read.** Get Values (`..._sheets_v4_values_get_cells_all`) returns rows in `{{$Read.result.response.values}}`: an array of arrays, the first row is the header, numbers come as **text**.

- Without the header: `slice(rows; 1)`. A row by value in column 0: `get(rows; "#(0==\"1043\")")`. All matching rows: `"#(3==\"new\")#"`. One column: `map(rows; "1")`.
- **Empty cells at the end of a row are missing**, so the value is `null` and `!= ""` is true for it. Check with `empty(...)`.
- `sum` over a column fails because the values are text. Convert item by item, or use a small JavaScript node without a connection.

**Write.**

- Many rows: one Add Multiple Rows node (`..._sheets_v4_batch_new_rows_range`), no Iterator. The sheet is chosen by `worksheet_id` (a number, reading uses `worksheet_name`), the rows go into `_$rows_data`. Pass the array itself, `{{$Prepare.rows}}`. If Update Rows (range) receives the rows as a string (`jsonStringify`), it answers `success` and writes nothing.
- Add Single Row turns `0045` into 45 and writes the word `null` for an empty value. Give empty fields a default, `ifEmpty(x; "")`. Keep leading zeros with an apostrophe and `USER_ENTERED` (`'{{$In.code}}`), or use Add Multiple Rows with `RAW`.
- Update Single Row leaves a column untouched when its value is empty, but a lone apostrophe clears the cell. For a value that may be missing: `{{ if(empty($In.phone); ""; "'" + $In.phone) }}`.
- After a test write, read the sheet back. `success` does not prove that the cell changed.

## Global variables

`set_global_variables` keeps a value between runs, `{{ %.name }}` reads it and gives `null` when it does not exist. They are shared by **all scenarios of the account**, so use a specific name such as `orders_sync_last_id`. For values inside one run use `set_variables` and `_`.

## Knowledge base (RAG)

- `rag_add` loads a file (`content` = `{{$File.file.content}}`), `rag_search` answers with fragments. Both need `rag_storage_id`, the user creates the storage in the editor (Data Storage) and copies the ID from the page address.
- A new file is found only after about two minutes. Until then the search answers with an empty result and no error.
- A bot over a knowledge base is an `ai_agent` with `rag_search` as a tool and `fromAIAgent` in `question`. Embedding nodes are not needed.

## Required although the schema says optional

MCP does not fill in defaults, these nodes fail without the values:

| Node | Send explicitly |
|---|---|
| Telegram, send message | `parseMode`, for example `"Plain Text"` |
| Google Calendar, create event | empty lists for `_$attendees`, `_$reminders_overrides`, `_$recurrence` |

An error like `Cannot read properties of undefined` or `... is not iterable` on another app node usually has the same cause: set its optional select and list fields.
