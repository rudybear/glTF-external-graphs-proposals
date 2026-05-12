# Examples

Worked JSON examples for the scenarios described in the RFC documents.
These are illustrative — they are not validated against a JSON schema
(the schema isn't part of this draft yet) and some socket-typing
details are simplified for readability.

| File | Demonstrates | Documents |
|---|---|---|
| `01-minimal-external-graph.gltf` + `01-cube-spin.gig` | Simplest possible external graph: one host, one URI reference, no bindings | [0001](../0001-storage-mechanism.md) |
| `02-bound-door-host.gltf` + `02-door-controller.gig` | Reusable graph with `{$name}` bindings supplied by host | [0003](../0003-binding-model.md) |
| `03-multi-graph-composition.gltf` | Inline fallback + external main, with `fallback` index for resolution failure | [0006](../0006-compatibility-analysis.md) |
| `04-glb-embedded-graph.gltf` | External graph payload embedded inside a `.glb` via `bufferView` | [0001 § GLB embedding](../0001-storage-mechanism.md) |
| `05-graph-with-imports.gig` | A graph file importing a shared library of declarations | [0004](../0004-multi-graph-composition.md) |

## Reading order

`01` then `02` are the two examples to start with. `02` is the
load-bearing one for the binding model and is the closest analogue
to how authors would actually use the proposal.

`03` shows the recommended L1-compat authoring pattern.

`04` and `05` are advanced — read after the binding model is clear.
