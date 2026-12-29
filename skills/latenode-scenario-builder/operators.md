---
name: operators
description: Load when documentation of operator for templates is needed.
---

## Prefer operators over a JavaScript node
Before adding a JavaScript node, check whether the task can be done with template operators/functions. Operators are cheaper, faster (no cold start), and easier to maintain. For normal data iteration (running node chains per item in a list), prefer the **Iterator node** instead of a JS loop. Reach for a JS node only when the logic genuinely exceeds operator and Iterator capabilities — e.g. complex multi-step transforms, custom parsing beyond `split`/`replace`/regex, or calling libraries.
Quick "can operators do this?" checklist:

| Need                                  | Use                                                                             |
|---------------------------------------|---------------------------------------------------------------------------------|
| Conditionals                          | `if`, `switch`, `ifEmpty`                                                       |
| String work                           | `replace`, `split`, `substring`, `toLower`, `toUpper`, `trim`, `matchesPattern` |
| Arrays                                | `map`, `sort`, `distinct`, `merge`, `slice`, `join`                             |
| Iterating a list (run nodes per item) | Iterator node                                                                   |
| Math                                  | arithmetic (`+ - * / mod`), `sum`, `average`, `min`, `max`, `round`             |
| Dates                                 | `parseDate`, `formatDate`, `addMinutes`/`addHours`/`addDays`/`addMonths`        |
| Hashing / encoding                    | `md5`, `sha1`, `sha256`, `sha512`, `base64`, `encodeURL`                        |
---
## Identifiers (constants)
| Identifier  | Type      | Value                              |
|-------------|-----------|-------------------------------------|
| `null`      | null      | null                                |
| `true`      | bool      | true                                |
| `false`     | bool      | false                               |
| `now`       | date      | current UTC time in RFC3339 format  |
| `timestamp` | timestamp | current time as unix timestamp      |
| `space`     | string    | a single space character `" "`      |
### Data access syntax

These are the **only** prefixes, do not mix them (`{{$_.data}}` and `{{$%.data}}` are wrong):

| Prefix | Description |
|---|---|
| ``$Name.`field` `` or ``$N.`field` `` | Node output (e.g. ``$WebhookTrigger.`body`.`id` ``) |
| ``_.`field` `` | Execution context variables |
| ``%.`field` `` | Global variables |
| ``#connId.`field` `` | Connection data |
| ``^.fileId.`field` `` | User file access |
---
## Operators
Use parentheses `()` to group sub-expressions for logical and mathematical isolation / precedence, e.g. ``{{ ($1.`a` + $1.`b`) * 2 }}`` or ``{{ ($1.`x` > 0) and ($1.`y` > 0) }}``.
### Comparison (return `bool`)
| Operator     | Description           | Argument types           |
|--------------|-----------------------|--------------------------|
| `=`          | Equal. Write one `=`: `==` runs, but the editor splits it into two blocks, and `= =` hangs the run | number, string, date     |
| `!=`         | Not equal             | number, string, date     |
| `>`          | Greater than          | number, string, date     |
| `>=`         | Greater or equal      | number, string, date     |
| `<`          | Less than             | number, string, date     |
| `<=`         | Less or equal         | number, string, date     |
String comparisons are lexicographic and **case-sensitive**: comparison is character-by-character, a lowercase letter is treated as greater than its uppercase counterpart, and the presence of a character is greater than its absence (so `"AB" > "A"`).
### Arithmetic
| Operator | Description                                                                 | Arguments                         |
|----------|-----------------------------------------------------------------------------|-----------------------------------|
| `+`      | Addition or string concatenation                                            | (number, number) or (string, any) |
| `-`      | Subtraction. With a single operand, negates it (unary minus). If both args are date — returns difference in milliseconds | (number) or (number, number) or (date, date) |
| `*`      | Multiplication                                                              | (number, number)                  |
| `/`      | Division                                                                    | (number, number)                  |
| `mod`    | Integer modulo (remainder)                                                  | (number, number)                  |
### Boolean
| Operator | Description     | Arguments    |
|----------|-----------------|--------------|
| `and`    | Logical AND     | (bool, bool) |
| `or`     | Logical OR      | (bool, bool) |

After `and` / `or` never write a bare `not(...)`: everything to the left of it is ignored. Use `!=`, or wrap it: `{{ $A.x > 0 and (not(empty($A.y))) }}`.
---
## Functions

IMPORTANT — case sensitivity: every function and operator name below is **camelCase and case-sensitive**. Writing a lowercased variant (e.g. `ifempty` instead of `ifEmpty`, `fromaiagent` instead of `fromAIAgent`) is a different, unrecognized identifier and will fail at runtime. Always copy the exact casing shown here.

Never invent an operator or function name. If the needed operation is not listed in this reference, use another documented composition or a JavaScript node.

### Empty and mistyped values

A missing path is `null`, and most functions and `>` / `<` stop the run on `null` (`incorrect argument type`): `split`, `startsWith`, `contains`, `toLower`, `length`, `parseDate`. Put a default inside: `{{ toLower(ifEmpty($A.name; "")) }}`.

- `if` computes only the chosen value, so `{{ if(empty($A.d); "no date"; parseDate($A.d; "DD.MM.YYYY")) }}` is safe. `and` / `or` compute both sides, a guard next to the call does not help there.
- Do not wrap the whole condition of `if` in parentheses: `if((A); x; y)` fails with `incorrect arguments number`, `if(A; x; y)` works.
- `"a" + null` gives `anull`.
- `parseNumber` stops the run on text that is not a number. Let only numbers through with an edge condition: `{{ matchesPattern(ifEmpty($A.sum; "-"); "^-?[0-9]+([.][0-9]+)?\\z") }}`.
- **`$` inside a quoted text breaks the expression when a node reference follows it** (`can not parse data access with prefix $`). In a regular expression end the pattern with `\\z` instead of `$` (two backslashes in the expression, in general every backslash is doubled).
- **A value that may come as a number or as text** (`1000.01`, `"1 000,50"`, nothing): `{{ parseNumber(replace(replace(ifEmpty($A.sum; 0); " "; ""); ","; "."); ".") }}`, a non-breaking space needs one more `replace`. If it can also be junk, check the same `replace(...)` with `matchesPattern` inside an `if` first. Do not turn it into text with `+ ""`, that cuts the fraction. Comparing text with a number (`"1500" > 1000`) stops the run.
- A fraction loses its tail in text: `"total " + 12.5` gives `total 12`, `total {{$A.sum}}` prints `12.500000`. Use `formatNumber(x; 2; "."; ",")`.
- Quotes inside an expression stay plain even when the field itself holds JSON text: `{"day": "{{ formatDate(now; "YYYY-MM-DD") }}"}` works, `{{ formatDate(now; \"YYYY\") }}` inside that text is not parsed.

### Arithmetic
| Function | Arguments | Returns |
|---|---|---|
| `ceil(x)` | number | number — rounds up |
| `floor(x)` | number | number — rounds down |
| `round(x)` | number | number — rounds to a whole number, one argument only. Two digits: `round(x * 100) / 100` |
| `parseNumber(str; decimalSep)` | string, string | number — the separator is **required**. `1 200,50`: `parseNumber(replace(x; " "; ""); ",")` |
| `formatNumber(num; precision[; decimalSep[; thousandsSep]])` | number, number[, string, string] | string — formats number. Default separators: decimal=`,`, thousands=`.`. Decimal and thousands separators must differ |
### Arrays
| Function | Arguments | Returns |
|---|---|---|
| `add(array; elem; ...)` | array, any (2+ args) | array — appends element(s) to array |
| `join(array; sep)` | array, string | string — joins array elements with separator |
| `slice(array; start[; end])` | array, number[, number] | array — subarray from start (exclusive) to end (inclusive). Pass empty instead of start to slice from 0 |
| `merge(array; array; ...)` | array (2+ args) | array — concatenates multiple arrays |
| `map(array; key[; filterKey; filterValues...])` | array, string[, string, any...] | array — extracts values by gjson path key; optional filter by another key |
| `sort(array[; order[; key]])` | array[, string[, string]] | array — sorts array. order values: `"asc"` (default), `"desc"`, `"asc ci"`, `"desc ci"` |
| `distinct(array; key)` | array, string | array — deduplicates by gjson path key |
| `deduplicate(array)` | array | array — removes duplicate values |
### Aggregate (accept array of numbers OR variadic numbers)
| Function | Arguments | Returns |
|---|---|---|
| `average(array)` or `average(n1; n2; ...)` | array or number (1+) | number |
| `min(array)` or `min(n1; n2; ...)` | array or number (1+) | number |
| `max(array)` or `max(n1; n2; ...)` | array or number (1+) | number |
| `sum(array)` or `sum(n1; n2; ...)` | array or number (1+) | number |
### Control flow
| Function | Arguments | Returns |
|---|---|---|
| `if(cond; thenVal; elseVal)` | bool, any, any | any. The condition without outer parentheses |
| `ifEmpty(val; default)` | any, any | any — returns default if val is empty |
| `switch(val; case1; result1; ...[; default])` | any, (any, any)+, [any] | any — matches val against cases; optional trailing default. Fails with a bare `system error` when no case matches and the default equals `val`: write `ifEmpty(switch(val; case1; result1); val)` instead of `switch(val; case1; result1; val)` |
### Boolean / logic
| Function | Arguments | Returns |
|---|---|---|
| `not(x)` | bool | bool |
| `empty(x)` | any | bool — true if string/array/object is empty, or if null. Numbers and bools are never empty |
| `contains(container; item)` | (string\|number, string\|number) or (array, any) | bool |
| `length(x)` | string, array, or object | number — character count / element count / key count |
### Strings
| Function | Arguments | Returns |
|---|---|---|
| `startsWith(str; prefix)` | string, string | bool |
| `endsWith(str; suffix)` | string, string | bool |
| `matchesPattern(str; regex)` | string, string | bool — regexp match |
| `toLower(str)` | string | string |
| `toUpper(str)` | string | string |
| `replace(str; old; new)` | string, string, string | string — replaces all occurrences of plain text, no regular expressions |
| `trim(str)` | string | string — strips leading and trailing whitespace |
| `substring(str; start; end)` | string, number, number | string — unicode-aware slice from start (exclusive) to end (inclusive) |
| `indexOf(str; substr)` | string, string | number — unicode character position, or -1 if not found |
| `split(str; sep)` | string, string | array of string — each substring is trimmed, empty substrings are kept |
| `encodeURL(str)` | string | string — URL query encode |
| `decodeURL(str)` | string | string — URL query decode |
| `escapeMarkdown(str)` | string | string — escapes Markdown special characters |
| `jsonStringify(val)` | any | string — JSON.stringify |
| `md5(str)` | string | string — hex hash |
| `sha1(str)` | string | string — hex hash |
| `sha256(str)` | string | string — hex hash |
| `sha512(str)` | string | string — hex hash |
| `base64(str)` | string | string — base64 encoded |

Template data-access expressions resolve objects/arrays as JSON automatically when the destination field accepts structured data. Use `jsonStringify` mainly when you deliberately need a JSON **string**, especially to escape a value inside manually composed JSON text; do not stringify an object merely to pass it between normal structured fields.
### Date / time
Date values are accepted in RFC3339 format or as a unix timestamp (number).
`formatDate` and `parseDate` use [gostradamus](https://github.com/bykof/gostradamus) format tokens.

| Function | Arguments | Returns |
|---|---|---|
| `addMinutes(date; n)` | date, number | date |
| `addHours(date; n)` | date, number | date |
| `addDays(date; n)` | date, number | date |
| `addMonths(date; n)` | date, number | date |
| `setMinute(date; n)` | date, number | date — sets minute to n |
| `setHour(date; n)` | date, number | date — sets hour to n |
| `setDay(date; n\|weekday)` | date, number or string (e.g. `"Monday"`) | date — sets day of week. n in 1-7 stays within the current Sun-Sat week (1=Sun … 7=Sat); values outside roll into the previous/next week |
| `formatDate(date; format[; timezone])` | date, string, string | string — formats date using gostradamus pattern |
| `parseDate(str; format[; timezone])` | string, string, string | date — parses date string. If first arg is a number/timestamp, format is not required. **The timezone argument has no effect**, the text is always read as UTC. An empty string stops the run |

**Time left until a local deadline.** Bring `now` to the same local clock first, otherwise the result is off by the zone difference:

```text
{{ round((parseDate($A.due; "DD.MM.YYYY") - parseDate(formatDate(now; "DD.MM.YYYY"; "Europe/Berlin"); "DD.MM.YYYY")) / 86400000) }}   days
{{ round((parseDate($A.at; "DD.MM.YYYY HH:mm") - parseDate(formatDate(now; "DD.MM.YYYY HH:mm"; "Europe/Berlin"); "DD.MM.YYYY HH:mm")) / 3600000) }}   hours
```
### Data access
| Function | Arguments | Returns |
|---|---|---|
| `get(obj; path)` | object\|array, string | any — extracts value by gjson path. First match in a list: `get(list; "#(city==\"Berlin\")")`, all matches: `"#(price>10)#"`, a row of a table by column number: `"#(0==\"1043\")"` |
| `getGlobalVar(key)` | string | any — gets global variable by key. Stops the run with `record not found` if it does not exist yet, `{{ %.key }}` gives `null` instead |

`length(get(list; "#(...)#"))` counts characters. Put the selection into `set_variables` first, then take `length` of that.
### Agent / MCP input (context-restricted)
| Function | Arguments | Returns |
|---|---|---|
| `fromAIAgent(name; description)` | string, string | any — value the AI Agent supplies at runtime. **Only** inside nodes connected to an AI Agent (Agent Tools). 1st arg = parameter name the agent sees, 2nd = description of what to pass. |
| `fromMCP(name; description)` | string, string | any — value the MCP caller supplies. **Only** inside MCP scenarios (require an MCP Trigger + MCP Response). Same two-field principle as `fromAIAgent`. |
Both are FORBIDDEN outside their context — calling them in any other node/scenario throws at runtime (e.g. "The fromAIAgent operator can only be specified within nodes connected to the AI Agent node.").
Tip: most fields that accept `fromAIAgent`/`fromMCP` show a **Let AI Decide** button that inserts the correct placeholder and auto-generates a parameter name + description for you.
### Built-in AI
| Function | Arguments | Returns |
|---|---|---|
| `AskAI(prompt)` | string | string — sends `prompt` to the built-in AI and returns its text response |
Unlike `fromAIAgent`/`fromMCP`, `AskAI` works **anywhere** — in normal fields and in route conditions. Embed variables/node outputs into the prompt with `+` concatenation, e.g. `{{ AskAI("Is \"" + _.Text + "\" a negative review?") }}`.
Caveat: responses are non-deterministic — verify outputs before relying on them. For use in a route condition, instruct the AI to reply with a single word and compare it, e.g. `{{ AskAI("... return one word \"true\" or \"false\"") = "true" }}`.
---
## Routes & filters
- A route's Condition must evaluate to a boolean (`true`/`false`). If `true`, execution continues through that route; if `false`, it does not.
- All routes with a `true` condition fire. A **fallback route** fires only when none of them did, and a route without a condition always counts as `true`.
- To debug a filter, copy the same expression into a Set Variables node in a neighboring branch — its output shows the input values and the final `true`/`false` result.
---
When you are using concatenation of strings inside function arguments you must use + operator. For example: {{ $1.`body`.`id` + "_" + $1.`body`.`name` }}
When you type 2 independent templates there is no need to use + operator. For example: {{ $1.`body`.`id` }}_{{ $1.`body`.`name` }}
