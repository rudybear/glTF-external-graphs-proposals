# External Behavior Graphs for glTF (KHR_interactivity)

A design RFC exploring how to externalize `KHR_interactivity` behavior graphs
without changing the core glTF 2.0 JSON schema, while preserving forward and
backward compatibility with existing loaders.

> **Status:** Draft RFC, pre-Working-Group submission. Authored to feed into
> Khronos 3D Formats discussions around glTF 2.x and the upcoming
> `KHR_interactivity` ratification.

## Why

`KHR_interactivity` encodes behavior as a JSON behavior graph attached to the
glTF asset root. Real-world graphs — product configurators, XR experiences,
training simulations — are scripts in everything but name. Like other scripts
they grow large, want to be reused across assets, and benefit from being kept
in their own source-controlled files. Inlining every graph as JSON inside
`glTF` has the same drawbacks as inlining every shader source into a `.gltf`:
it blocks reuse, bloats the JSON chunk, and tangles asset and logic lifecycles.

## What this RFC proposes

A small sibling extension — working name **`KHR_interactivity_external`** —
that lets a graph entry inside `KHR_interactivity.graphs[]` carry a reference
to an external graph payload (file URI, `data:` URI, or `bufferView` inside a
`.glb`). The payload format is a thin self-describing wrapper around the
exact same graph object the inline form uses, so inline and external graphs
are runtime-interchangeable.

Companion mechanisms in scope:

- **Bindings**: a host-provided name → JSON Pointer map so an external graph
  can be reused across assets without hard-coding `/nodes/12`.
- **Imports**: one graph can import declarations / events / variables from
  another graph file, enabling shared libraries (math, animation, audio).
- **Binary container** (`.glig`): a GLB-style chunked binary for graphs that
  carry their own constant data. Sketch only in this round.

## Documents

| # | Document | Topic |
|---|---|---|
| 0 | [0000-overview.md](./0000-overview.md) | Motivation, goals, non-goals, glossary |
| 1 | [0001-storage-mechanism.md](./0001-storage-mechanism.md) | How an external graph is referenced from a glTF file |
| 2 | [0002-graph-file-format.md](./0002-graph-file-format.md) | The `.gig` JSON graph file format |
| 3 | [0003-binding-model.md](./0003-binding-model.md) | Cross-asset reuse: name → pointer bindings |
| 4 | [0004-multi-graph-composition.md](./0004-multi-graph-composition.md) | Imports, libraries, multi-graph dependencies |
| 5 | [0005-binary-container.md](./0005-binary-container.md) | `.glig` binary container sketch |
| 6 | [0006-compatibility-analysis.md](./0006-compatibility-analysis.md) | Back / forward compat with current loaders |
| – | [examples/](./examples/) | Worked JSON examples for each scenario |

## Compatibility stance

This RFC commits to four hard rules:

1. **No new core-spec changes.** Core glTF JSON schema is untouched. Every
   new field lives under `extensions.KHR_interactivity_external` (or the
   extension namespace of a graph file).
2. **Old loaders ignore gracefully.** A glTF 2.0 loader that knows nothing
   about either `KHR_interactivity` or `KHR_interactivity_external` loads the
   asset normally — geometry, materials, base animations all work. The asset
   is static, not broken.
3. **Inline and external are interchangeable.** A `KHR_interactivity`-aware
   runtime sees the same graph object after dereferencing the external
   payload; runtime semantics are identical.
4. **GLB-embeddable.** External graph bytes can live inside a `.glb` binary
   buffer via `bufferView`, so a single-file `.glb` with externalized graphs
   is possible.

## Quick example

A glTF asset that pulls its behavior graph from an external `.gig` file:

```json
{
  "asset": { "version": "2.0" },
  "extensionsUsed": ["KHR_interactivity", "KHR_interactivity_external"],
  "extensions": {
    "KHR_interactivity": {
      "graphs": [
        {
          "nodes": [],
          "extensions": {
            "KHR_interactivity_external": {
              "uri": "logic/door-controller.gig",
              "bindings": { "door": "/nodes/12", "handle": "/nodes/13" }
            }
          }
        }
      ],
      "graph": 0
    }
  }
}
```

The inline `graphs[0]` is an empty, no-op graph — valid per current
`KHR_interactivity` rules. Old `KHR_interactivity` loaders that don't know
the external extension see a graph that does nothing and load the rest of
the asset cleanly. New loaders fetch `door-controller.gig`, splice the
bindings into its JSON Pointer references, and run it.

## Authors

- Alexey Medvedev — initial draft

## License

Documents in this repo are licensed CC-BY 4.0, mirroring the Khronos glTF
spec conventions. JSON examples are public domain.
