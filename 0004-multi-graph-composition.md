# 0004 — Multi-Graph Composition

How a glTF asset addresses multiple graphs, and how a graph file can
depend on another graph file as a library.

## Layer 1 — multiple external graphs in one host asset

This falls out of the existing `graphs` array. Each entry can be
inline or external, in any combination:

```json
"graphs": [
  { "_": "inline-A", "nodes": [ /* ... */ ] },
  { "_": "ext-B", "nodes": [], "extensions": { "KHR_interactivity_external": { "uri": "B.gig" } } },
  { "_": "ext-C", "nodes": [], "extensions": { "KHR_interactivity_external": { "uri": "C.gig", "bindings": { "...": "..." } } } }
]
```

The `graph` selector picks one entry as the default active graph.
Resolvers MAY expose APIs to start additional entries on demand
(switching configurations, layered behaviors). The current
`KHR_interactivity` spec is silent on multi-graph start semantics —
this RFC also leaves it to the runtime, only constraining that any
graph in `graphs[]` is independently runnable.

### Cross-graph communication

Per the parent spec, graphs are isolated scopes. This RFC does **not**
relax that. If two graphs need to talk, they do it through the host:
via custom events with string `id` values that the host routes
between graphs, or via state stored at JSON Pointer locations both
graphs can read/write.

This is a deliberate non-change: it preserves the parent spec's
sandbox semantics, and it matches how scripts in other engines
communicate (events on a shared bus, not direct symbol references).

## Layer 2 — one graph file imports another

This is the more interesting case. A graph file can declare imports
of other graph files at its `imports[]` level
([0002 § imports](./0002-graph-file-format.md)):

```json
{
  "asset": { "version": "1.0" },
  "imports": [
    { "uri": "lib/easing.gig",  "as": "easing" },
    { "uri": "lib/audio.gig",   "as": "audio"  }
  ],
  "graph": { /* ... */ }
}
```

The imported file is **not** executed as a graph in its own right. It
is consumed as a *library* — three of its tables (`declarations`,
`events`, `variables`) are merged into the importing graph's
namespace under the `as` prefix.

### What gets merged

| In imported file | Surface in importing graph |
|---|---|
| `graph.declarations[i]` with `op: "math/easeInOutQuad"` | `op: "easing:math/easeInOutQuad"` |
| `graph.events[]` with `id: "beep"` | `id: "audio:beep"` |
| `graph.variables[i]` | exposed as a read-only ref binding `{$audio:masterVolume}` if the imported file marks it |
| `graph.nodes[]` | NOT imported. Imported files contribute declarations / events / variables only. Nodes never cross file boundaries. |
| `graph.types[]` | merged by structural equivalence (signatures must match across files; mismatches reject the import). |

**Nodes do not cross file boundaries.** This is the key constraint
that keeps composition simple: an import is a *table merge*, not a
*subgraph splice*. The DAG inside any one graph stays a DAG you can
reason about by reading one file.

### Why prefixes (`as`)

Prefixed names prevent collisions when two libraries define operations
with the same `op` string. They also make the source obvious in
authoring tools — `easing:math/easeInOutQuad` clearly comes from
the `easing` library.

### Import resolution order

1. Resolve imports recursively (graph files form a DAG; resolvers MUST
   reject cyclic imports with a diagnostic).
2. Merge declarations / events / variables under the declared `as`
   prefix. Conflicts within a single prefix (two declarations with
   identical `op` from the same import) reject the graph file per the
   parent spec's duplicate-declaration rule.
3. Validate the importing graph's `nodes[]` against the merged
   declaration table.

### Worked example: easing library

`lib/easing.gig`:

```json
{
  "asset": { "version": "1.0" },
  "graph": {
    "declarations": [
      { "op": "math/easeInOutQuad", "extension": "EXT_easing",
        "inputValueSockets":  { "t": { "type": "float" } },
        "outputValueSockets": { "value": { "type": "float" } } },
      { "op": "math/easeOutBack",   "extension": "EXT_easing",
        "inputValueSockets":  { "t": { "type": "float" } },
        "outputValueSockets": { "value": { "type": "float" } } }
    ],
    "nodes": []
  }
}
```

(Here the declarations are `extension: "EXT_easing"` because their
*semantic* is not built-in — a runtime that supports `EXT_easing`
implements the math; a runtime that doesn't gets the parent spec's
no-op fallback. The graph file format and the declaration-extension
mechanism cleanly compose.)

Importer:

```json
{
  "imports": [{ "uri": "lib/easing.gig", "as": "ease" }],
  "graph": {
    "declarations": [
      { "op": "ease:math/easeInOutQuad", "extension": "EXT_easing", "inputValueSockets": {...}, "outputValueSockets": {...} }
    ],
    "nodes": [ /* uses declarations[0] */ ]
  }
}
```

Note the importer **re-declares** the imported declaration in its own
`declarations[]`. This is a deliberate design choice — see § Why
re-declare.

### Why re-declare (alternative considered: implicit declaration injection)

The simpler alternative: merge the imported declarations directly into
the importing graph's runtime declaration table without forcing the
author to re-declare. Pros: less boilerplate. Cons:

- The importing graph's `nodes[].declaration` indices then implicitly
  refer to a merged table whose contents depend on imports, which
  makes the file hard to read in isolation.
- A tool can no longer validate a graph file's `nodes[]` against its
  literal `declarations[]` — it must first chase the imports.

Re-declaring keeps each file locally complete: `declarations[]` is
authoritative for the indices used in `nodes[]`, and `imports[]` is
metadata that tells the resolver where to find the *semantic*
implementations. Validation stays a one-file operation.

### Import dependency on bindings

An imported file MAY itself declare `bindings[]`. The importing graph
MUST satisfy these bindings — either by passing them through from its
own bindings, or by supplying constant pointers. We define a
`bindings` block on `imports[]` entries for this:

```json
"imports": [
  {
    "uri": "lib/audio.gig",
    "as": "audio",
    "bindings": {
      "speaker": "{$mainSpeaker}",
      "muteVar": "/extensions/MyApp/muteState"
    }
  }
]
```

Values here can themselves reference the importing graph's bindings
(`{$mainSpeaker}` looks up the importer's `mainSpeaker`), composing
naturally.

## Layer 3 — graph dependencies recorded for tooling

Each graph file can carry a manifest of every URI it transitively
depends on. The resolver builds this from `imports[]` and any
`bufferView`-vs-`uri` choices in the host glTF. Tooling (DCC plugins,
glTF validators, content-pipeline scripts) can use it for packaging
and content-addressed caching.

This RFC doesn't define a separate manifest file — the dependency
graph is recoverable by walking `imports[]`. A future revision could
add an optional `dependencies` field to the asset block of a graph
file for resolution-cache hints, but it's not load-bearing.

## What this doesn't enable (intentionally)

- **Sub-graph splicing.** No "instantiate library subgraph S inside my
  graph with these wires." That's a richer feature requiring node-
  level renumbering and external entry-point semantics; doable later,
  but not in v1.
- **Polymorphic graphs / generics.** No type parameters across imports
  — `types[]` is merged by structural identity, full stop.
- **Cross-graph variables.** Imports expose variables for read at most
  (binding-style), not as live shared state. Live shared state goes
  through the host (pointer/get/set on host JSON Pointer locations).

These are all reasonable v2 features. The v1 design optimises for
"the simplest thing that lets authors ship reusable libraries."
