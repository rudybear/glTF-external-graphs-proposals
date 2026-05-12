# 0002 — Graph File Format (`.gig`)

The on-disk JSON form of a standalone graph: one self-contained file
holding exactly one graph object plus a thin glTF-shaped envelope.

## Why an envelope rather than a raw graph object

The minimum viable graph file is the inner graph object verbatim:

```json
{ "types": [], "variables": [], "events": [], "declarations": [], "nodes": [...] }
```

This works for trivial cases. It fails for everything authors will
actually do:

- Declaring third-party operations the graph uses (needs
  `extensionsUsed` at the file level).
- Telling the host glTF which bindings the graph requires (needs an
  `imports`-like manifest).
- Carrying constants too large for JSON (audio clips, lookup tables —
  needs `buffers` / `bufferViews`).
- Versioning the file independently of the host glTF.

So the file mirrors a minimal `glTF.json` shape. This has the secondary
benefit that authoring tools can reuse the glTF JSON infrastructure they
already have.

## Top-level shape

```json
{
  "asset": {
    "version": "1.0",
    "generator": "<author tool>",
    "copyright": "<optional>",
    "minVersion": "1.0"
  },
  "extensionsUsed": ["KHR_interactivity"],
  "extensionsRequired": [],
  "buffers": [],
  "bufferViews": [],
  "graph": { "types": [], "variables": [], "events": [], "declarations": [], "nodes": [...] },
  "bindings": [],
  "imports": [],
  "extensions": {},
  "extras": {}
}
```

### `asset`

Same role as in glTF. The `version` is the **graph file format**
version, not the glTF version. This RFC defines `1.0`. `minVersion`
follows the same forward-compat convention as glTF's asset block.

### `extensionsUsed` / `extensionsRequired`

Lists the interactivity extensions referenced by the graph's
`declarations[]`. `KHR_interactivity` itself is always implied. Third-
party declaration providers (e.g., `KHR_interactivity_physics`,
`EXT_audio_nodes`) MUST be declared here so the host runtime knows what
to enable.

### `buffers` / `bufferViews`

Exactly as in glTF — they let the graph carry binary blobs (large
constant tables, embedded audio for a `audio/play` node, etc.).
`buffers[].uri` may be a relative path, `data:` URI, or omitted for the
`.glig` binary form's internal `BIN` chunk.

### `graph`

The graph object. Exactly the same schema as a `graphs[]` entry inside
a host glTF — same `types`, `variables`, `events`, `declarations`,
`nodes` arrays, same intra-graph indexing, same DAG rules. **This is
what makes inline and external interchangeable**: the resolver lifts
`graph` out of the file and uses it as if it had been inlined.

### `bindings`

Declares the host-bindings the graph **requires**. Each entry:

```json
{ "name": "door", "kind": "ref" | "int", "description": "<author hint>" }
```

The host glTF MUST supply a value for every binding (see
[0003-binding-model.md](./0003-binding-model.md)). Naming follows JSON
identifier conventions: alphanumeric + underscore, no leading digit.

### `imports`

Declares other graph files this one depends on. Each entry:

```json
{ "uri": "shared/math-extras.gig", "as": "math_extras" }
```

The `as` prefix scopes the imported declarations / events / variables.
See [0004-multi-graph-composition.md](./0004-multi-graph-composition.md).

### `extensions` / `extras`

Standard glTF extension hooks at the file root, in case the graph file
itself carries extension data (e.g., signature metadata, authoring
provenance).

## Pointer-template additions

Inside the graph, pointer-template strings retain their existing
syntax (`/nodes/[index]/scale`, `{name}` for ref sockets) **and** gain
one new form: `{$bindingName}` — a *file-level* binding that the host
substitutes at resolve time. See
[0003-binding-model.md](./0003-binding-model.md) for the substitution
rules and equivalence with `{name}` ref sockets.

`$` is a safe sigil here because RFC 6901 forbids it as an escape
character — it can never appear in a normal JSON Pointer segment, so
parsers can distinguish file-bindings from ordinary path components
without ambiguity.

## Worked example: a reusable door controller

```json
{
  "asset": { "version": "1.0", "generator": "BabylonJS Visual Scripting 6.x" },
  "extensionsUsed": ["KHR_interactivity"],

  "bindings": [
    { "name": "door",   "kind": "ref", "description": "the rotating leaf node" },
    { "name": "handle", "kind": "ref", "description": "the grabbable handle node" }
  ],

  "graph": {
    "types": [
      { "signature": "float" },
      { "signature": "bool" }
    ],
    "variables": [
      { "type": 1, "value": [false] }
    ],
    "events": [
      { "id": "doorOpened" },
      { "id": "doorClosed" }
    ],
    "declarations": [
      { "op": "event/onStart" },
      { "op": "pointer/interpolate" },
      { "op": "variable/set" },
      { "op": "variable/get" },
      { "op": "event/send" },
      { "op": "flow/branch" }
    ],
    "nodes": [
      {
        "declaration": 0,
        "flows": { "out": { "node": 5 } }
      },
      {
        "declaration": 1,
        "configuration": { "pointer": { "value": ["/nodes/{$door}/rotation"] } },
        "values": { "target": { "value": [0, 0.707, 0, 0.707] }, "duration": { "value": [0.4] } }
      }
    ]
  }
}
```

The pointer template `/nodes/{$door}/rotation` is the load-bearing
piece. `{$door}` resolves at load time to whatever JSON Pointer the
host glTF supplied as the `door` binding. If the host bound
`door → /nodes/12`, the executable pointer is `/nodes/12/rotation`.

## File extension and MIME type

- File extension: **`.gig`** (glTF Interactivity Graph).
- MIME: `application/gltf-interactivity+json` (registered under the
  same family pattern as `model/gltf+json`).

The binary counterpart is `.glig` —
see [0005-binary-container.md](./0005-binary-container.md).

## Validation rules

A graph file is valid iff:

1. `asset.version` is `"1.0"`, or `minVersion` ≤ `"1.0"`.
2. `graph` is present and is a valid `KHR_interactivity` graph object
   per the parent spec.
3. Every name in `bindings[].name` is unique and ASCII-identifier-safe.
4. Every `{$name}` token used inside pointer templates resolves to
   an entry in `bindings[]`.
5. Every entry in `imports[]` has a unique `as` prefix.
6. All declarations referenced from `nodes[].declaration` exist and
   are either built-in `KHR_interactivity` ops, ops provided by an
   extension listed in `extensionsUsed`, or imported via `imports[]`.

Invalid graph files cause the host's resolver to fall back per
[0001-storage-mechanism.md § Resolution algorithm](./0001-storage-mechanism.md).
