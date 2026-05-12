# 0000 — Overview

## Motivation

`KHR_interactivity` adds a behavior-graph runtime to glTF: a DAG of nodes
that read/write JSON-Pointer-addressed state inside the host asset, fire
custom events, and orchestrate animations. The spec is intentionally
script-shaped — `event/onStart`, `event/onTick`, `flow/sequence`,
`variable/get`, `pointer/set`, plus arithmetic and control flow.

Once authors start treating it as a scripting layer (and they will — the
companion extensions `KHR_node_hoverability`, `KHR_node_selectability` and
`KHR_node_visibility` make the asset itself interactive), three pressures
push toward external storage:

1. **Size.** A configurator graph for a 50-SKU product is thousands of
   nodes. Inlining it inflates the `glTF` JSON chunk for every consumer of
   the asset, even those that never run the graph.
2. **Reuse.** The same "door with handle" controller wants to ship with
   every door asset; the same "physics-driven bobbing" graph wants to
   apply to every floating object. Today the only way to share is
   copy-paste.
3. **Lifecycle separation.** Asset DCC tools (Blender, Maya, Substance)
   ship the visuals; behavior is authored in node-graph editors
   (Babylon Visual Scripting, Needle, Unreal-style Blueprint exports).
   Forcing those tools to round-trip through a single `glTF` file is
   awkward and version-control-hostile.

External graphs are the natural answer, and the spec already leans that
way: `graphs` is a plural array; graphs are isolated scopes; references
into the host asset are exclusively JSON Pointer strings (no opaque
indices to fix up on splice).

## Goals

- **G1.** A graph can be stored outside the glTF JSON, in its own file
  (`.gig` JSON, `.glig` binary) or inside the host `.glb` as a buffer view.
- **G2.** Inline graphs and external graphs are runtime-interchangeable —
  a runtime that resolves external references ends up with the same in-
  memory graph it would have built from the inline form.
- **G3.** Old loaders ignore externalized graphs gracefully (static
  asset still renders).
- **G4.** No changes to the core glTF 2.0 JSON schema. Everything lives
  inside extension namespaces.
- **G5.** A graph file can be shipped once and bound to many host
  assets — node, animation, material references resolved at load time
  via host-supplied bindings.
- **G6.** Multiple graphs per asset compose: one graph can import
  declarations / events / variables from a graph library.

## Non-goals

- **NG1.** Defining a script language beyond what `KHR_interactivity`
  already specifies. The proposal is a packaging and reference layer; the
  semantic surface is unchanged.
- **NG2.** Streaming or partial graph load. Out of scope — graphs are
  small enough that whole-file fetch is fine for a first pass.
- **NG3.** Hot-reload / runtime patching. A nice property to preserve
  but not designed for explicitly.
- **NG4.** Cryptographic signing, DRM, IP protection. The container
  format leaves room for a hash field; signing is a separate concern.

## Glossary

| Term | Meaning |
|---|---|
| **Host glTF** | The `.gltf` / `.glb` asset whose `extensions.KHR_interactivity` is being processed. |
| **Graph entry** | One element of `extensions.KHR_interactivity.graphs[]`. May be inline or external. |
| **Inline graph** | A graph entry whose body (`types`, `variables`, `events`, `declarations`, `nodes`) is given directly in the host glTF JSON. The form `KHR_interactivity` defines today. |
| **External graph** | A graph entry whose body lives outside the host glTF JSON, referenced by URI, data URI, or buffer view. |
| **Graph file** | A standalone file or byte blob holding one graph object plus its own envelope. `.gig` = JSON form, `.glig` = binary form. |
| **Binding** | A host-supplied mapping from a logical name (e.g. `door`) to a JSON Pointer (e.g. `/nodes/12`). Lets a graph file be reused across assets. |
| **Import** | A graph file's reference to another graph file, used as a library of declarations / events / variables. |
| **Resolver** | The runtime component that turns a graph entry (inline or external) into a single, fully bound in-memory graph ready to execute. |

## Design constraints inherited from `KHR_interactivity`

Recapping the parts of the existing spec the RFC must respect — these are
the load-bearing facts the design pivots on:

- The extension is attached **only at the asset root** `extensions` object.
- Top-level shape is `{ "graphs": [...], "graph": <int default = 0> }`.
- Each graph contains five intra-graph-indexed arrays: `types`,
  `variables`, `events`, `declarations`, `nodes`. All optional, all default
  to empty.
- Graphs are isolated scopes. There is no cross-graph reference in the
  current spec.
- Node→node wiring inside a graph uses **indices, not ids** — values
  reference a strictly-lower-indexed node, flows a strictly-higher-indexed
  node. This guarantees DAG-ness.
- References to glTF resources are always **JSON Pointer strings**
  (RFC 6901) carried in pointer-template configuration values, with
  `[name]` for integer sockets and `{name}` for ref sockets. Reference
  values are themselves JSON Pointer strings.
- External event identification is via a string `id` on the event.
- Unknown declarations are silently demoted to no-ops — explicit
  forward-compat hook.
- An empty graph object is valid.

The proposal exploits the last two facts hard: empty graphs are the
graceful-degradation surface for old loaders, and the
no-op-on-unknown-declaration rule lets new built-in operations evolve
without breaking older runtimes.

## Reading order

If you only have ten minutes:
1. This document.
2. [0001-storage-mechanism.md](./0001-storage-mechanism.md) — the core
   JSON-level proposal.
3. [0006-compatibility-analysis.md](./0006-compatibility-analysis.md) —
   the back/forward compat story.

The rest fills in the layers (graph file shape, bindings, imports, binary
container).
