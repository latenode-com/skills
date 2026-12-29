---
name: iterator_node
description: Load when working with iterator node.
---

### Iterator node

The Iterator processes a JSON array or object one item at a time. Use it when a node chain must run once per item. Prefer template operators for transformations that do not require per-item node execution.

#### Connector rule

The Iterator card has two different outputs:

- **Top cycle connector** — **body of the loop**. The node runs **once per item** (5 items → 5 runs).
- **Right connector** — **after the loop**. The node runs **once**, when the cycle has finished.

#### How to save through MCP

Both connectors can be saved through MCP.

| What we do | Result |
|---|---|
| Cycle body only (`parameters.nodes`, cycle root has empty `prevNodes`) | Works |
| Same save: cycle body **and** a right-side post-loop node | Works — cycle stays in `parameters.nodes`; post-loop has `prevNodes` on the Iterator |
| Later separate save: add a right-side post-loop node | Works — `parameters.nodes` is kept |

On `create_scenario` / `patch_scenario` / `update_scenario`, cycle templates use `$` + node name as `get_scenario` returns (`{{$iterator_0.value}}`) or a canvas number (`{{$2.value}}`). Both work.

- `data` is a string containing JSON or a runtime expression that resolves to an array/object.
- Arrays iterate over values; objects iterate over key-value pairs.
- Do not connect the cycle chain back to the Iterator.

#### MCP representation

Cycle nodes are **not nested objects** inside `Iterator.parameters.nodes`.

1. Keep every node, including cycle nodes, in the scenario's top-level `nodes` array.
2. Set `Iterator.parameters.nodes` to a string array containing the names of the cycle-root nodes:

```json
{
  "data": "[1,2,3,4,5]",
  "nodes": ["set_variables_0"]
}
```

3. A cycle-root node uses empty `prevNodes`.
4. Later nodes in the same cycle chain remain top-level and reference preceding cycle-node names through `prevNodes`.
5. A post-loop node is also top-level and references the Iterator through `prevNodes`. That is the **right** connector. It may be in the same `create_scenario` / `patch_scenario` / `update_scenario` as the cycle body.
6. Multiple cycle roots are represented by multiple names in `parameters.nodes`.

`name` values are structural identifiers used by `prevNodes` and `parameters.nodes`. They are **not** runtime data references.

#### Required MCP creation sequence

1. `create_scenario`: trigger + Iterator + cycle nodes. Cycle roots listed in `parameters.nodes`. Cycle-root `prevNodes` empty. Optional: post-loop nodes with `prevNodes` pointing at the Iterator (right connector).
2. `get_scenario`: a real cycle keeps `parameters.nodes`. Cycle roots still have empty `prevNodes` (they must not point at the Iterator). Post-loop nodes **do** point at the Iterator.
3. `run_scenario_once`: `executedNodesCount` for the cycle node equals the item count; each post-loop node runs once.

`get_scenario` returns cycle templates as `$` + node name (`{{$iterator_0.value}}`). Write that form, or a canvas number (`{{$2.value}}`). Never send a cycle-root `prevNodes` pointing at the Iterator — that is the right connector, not the cycle.

#### Runtime data paths

If the Iterator is named `iterator_0` (canvas node 2), both of these work:

- Current index: `{{$iterator_0.index}}` or `{{$2.index}}`
- Current value: `{{$iterator_0.value}}` or `{{$2.value}}`
- Nested value: `{{$iterator_0.value.id}}`

If `data` comes from node 1:

```json
{
  "data": "{{$1.body.items}}"
}
```

#### Verified MCP example

This exact representation was verified through the live MCP. The Iterator executes once and `set_variables_0` executes five times.

```json
{
  "name": "Iterator runtime example",
  "nodes": [
    {
      "name": "run_once_0",
      "typeAlias": "run_once",
      "parameters": {
        "user_params": []
      }
    },
    {
      "name": "iterator_0",
      "typeAlias": "iterator",
      "parameters": {
        "data": "[1,2,3,4,5]",
        "nodes": ["set_variables_0"]
      },
      "prevNodes": {
        "run_once_0": {}
      }
    },
    {
      "name": "set_variables_0",
      "typeAlias": "set_variables",
      "parameters": {
        "variables": {
          "key": "{{$2.value}}"
        }
      },
      "prevNodes": {}
    }
  ]
}
```

Verified execution:

```json
{
  "executedNodesCount": {
    "run_once_0": 1,
    "iterator_0": 1,
    "set_variables_0": 5
  },
  "nodeOutputs": {
    "iterator_0": "{\"index\":4,\"value\":5}",
    "set_variables_0": "{\"key\":5}"
  }
}
```

#### Object iteration

Live output for `{"a":10,"b":20}` ended as `{"key":"b","value":20}` with `executedNodesCount` 2 on the cycle node. Inspect a real execution before assuming extra fields.

#### Data-flow limitations

- Cycle nodes can read upstream data and outputs from earlier nodes in their own cycle chain.
- Post-loop nodes cannot read outputs produced inside the cycle chain, they get `null`. Collect results in a scenario variable, see below.
- A node that throws on one item stops the loop and the whole scenario. Turn on Ignore errors for that node (`SKILL.md` → "Errors, retry and polling") if the other items must go on. An HTTP 404/500 answer does not throw.
- To skip an item, put a `condition` on an edge inside the cycle.
- A two-node cycle (`cycle_a` → `cycle_b` via `prevNodes`) works when the cycle root stays in `parameters.nodes`. Both nodes run once per item.

#### Collect results from the loop

Inside the cycle, a `set_variables` node appends to a scenario variable. No initial value and no JavaScript is needed, the variable is empty at the start of every run:

```json
{ "name": "Collect", "typeAlias": "set_variables", "parameters": { "variables": { "acc": "{{ add(_.acc; $Load.body.title) }}" } }, "prevNodes": { "Load": {} } }
```

After the loop read `{{ _.acc }}`, for example `{{ join(_.acc; ", ") }}`, `{{ length(_.acc) }}` or, for collected objects, `{{ sum(map(_.acc; "price")) }}`.

- For an empty input list `_.acc` is `null`: `{{ if(empty(_.acc); 0; length(_.acc)) }}`.
- Objects are stored as JSON strings. `map(_.acc; "field")` works on them, a direct `_.acc.[0].field` does not. If the next step needs a real list of objects, build it in one JavaScript node instead.
- Do not use a global variable for this, it keeps the values of the previous run.
- To write many rows into a table, no loop is needed, see **[Data and app nodes](data_and_app_nodes.md)**.

#### Loop inside a loop

The outer `nodes` names only the inner Iterator, the working chain is a cycle root of the **inner** one: outer `"nodes": ["Inner"]`, inner `"data": "{{$Outer.value.items}}", "nodes": ["Work"]`. `Work` reads both `$Outer.value` and `$Inner.value`. An empty inner list is skipped. Post-loop nodes go on the outer Iterator.

#### Files in a loop

A JavaScript node returns the list as `files: files(["a.txt", "b.txt"])`. Iterate `{{$Make.files}}`, inside the cycle the file is `{{$Each.file.content}}`, its name `{{$Each.file.filename}}`. An array of `file(...)` calls or a file inside an object gives `null`. Captions go in a second list, read by number: `{{ get($Make.titles; $Each.index) }}`.

#### Testing

- Verify that `data` resolves to an array/object.
- Use `run_scenario_once` for end-to-end testing.
- Inspect `get_execution.executedNodesCount` to prove the cycle node ran once per item.
- Use non-destructive cycle actions until the loop behavior is verified.
