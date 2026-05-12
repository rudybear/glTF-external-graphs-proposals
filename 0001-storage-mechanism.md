# 0001 — Storage Mechanism

How a glTF asset references an external behavior graph, at the JSON level.

## Where the reference attaches

A graph entry is one element of
`extensions.KHR_interactivity.graphs[]`. Today the entry is an inline
graph object; the spec already allows graph entries to be empty, and per
glTF rules any JSON object may carry an `extensions` field. We use this
to attach the external reference **on the graph entry itself**:

```json
"graphs": [
  {
    "nodes": [],
    "extensions": {
      "KHR_interactivity_external": {
        "uri": "logic/door-controller.gig"
      }
    }
  }
]
```

The host graph object is left with empty arrays (the defaults), so an
old `KHR_interactivity` loader that doesn't recognise
`KHR_interactivity_external` validates it as an empty no-op graph and
moves on. A new loader recognises the extension, fetches the payload,
and *replaces* the graph entry with the resolved graph for runtime
purposes.

> **Design note.** We deliberately do **not** add a `uri` field directly
> to the `KHR_interactivity` graph schema. That would either force a
> change to `KHR_interactivity` itself (which the WG can also choose to
> do, see § Alternative below) or break the rule that `graphs[].uri`
> must mean something to a vanilla `KHR_interactivity` loader. Living
> under our own extension namespace keeps the contract clean.

## The external reference object

`KHR_interactivity_external` on a graph entry has the following shape:

```json
{
  "uri": "string (URI reference) — optional",
  "bufferView": "integer — optional",
  "byteOffset": "integer (default 0) — optional, only with bufferView",
  "byteLength": "integer — optional, only with bufferView",
  "mimeType": "string — optional, see § MIME",
  "hash": { "algorithm": "sha-256", "value": "<hex>" }  ,
  "bindings": { "<name>": "<JSON Pointer>" },
  "fallback": "integer — optional, see § Fallback"
}
```

### `uri` / `bufferView`

Exactly one of `uri` or `bufferView` **MUST** be present.

- `uri` follows the same conventions as `image.uri` and `buffer.uri` in
  core glTF: a relative path resolved against the host asset, an
  absolute URL, or a `data:` URI. The MIME parameter on a `data:` URI
  takes precedence over the `mimeType` field.
- `bufferView` is an index into the host asset's `bufferViews[]`. This
  is the GLB-embedding path: the graph payload lives inside the
  binary buffer of a `.glb`, accessed as a normal byte range.
  `byteOffset` / `byteLength` are optional sub-slice overrides; if
  absent the whole buffer view is used.

`bufferView` and `uri` use core-spec mechanisms already in glTF 2.0 — we
don't define a new dereferencing layer.

### `mimeType`

Two values are defined by this RFC:

| MIME | Meaning |
|---|---|
| `application/gltf-interactivity+json` | The payload is a `.gig` graph file (UTF-8 JSON, see [0002](./0002-graph-file-format.md)). |
| `model/gltf-interactivity-binary` | The payload is a `.glig` binary container (see [0005](./0005-binary-container.md)). |

If `mimeType` is omitted, the resolver SHOULD sniff: a payload starting
with the four bytes `glig` is binary; a payload whose first non-
whitespace byte is `{` is JSON. Loaders that prefer not to sniff MAY
require `mimeType` for `bufferView` references.

### `hash`

Optional content hash for caching and integrity verification. The
`algorithm` field is open-ended (currently `sha-256`); the `value` is
the lowercase hex digest of the raw payload bytes. Resolvers MAY use
this to deduplicate fetches across multiple graph entries (or across
multiple host assets) that reference the same payload.

### `bindings`

Host-supplied name → JSON Pointer map injected into the graph's
namespace at resolve time. Covered in detail in
[0003-binding-model.md](./0003-binding-model.md). At this layer it is
just a string map carried alongside the reference.

### `fallback`

Optional integer pointing at another entry in `graphs[]`. If the
external payload cannot be resolved (network failure, missing bufferView,
hash mismatch), the resolver SHOULD fall back to the graph at that
index. Useful for shipping a degraded inline behavior alongside the
full external one. See [0006](./0006-compatibility-analysis.md).

## Resolved graph: how inline and external converge

After resolution, every entry in `graphs[]` is one of:

- An inline graph object, byte-for-byte identical to what was authored.
- An external reference that has been resolved into the same shape as
  an inline graph object, with `bindings` already substituted into
  pointer templates (see [0003](./0003-binding-model.md)).

The runtime that executes the graph is unaware of where it came from —
this is **G2** from the overview.

## Resolution algorithm

For each entry `g` in `graphs[]`:

1. If `g.extensions.KHR_interactivity_external` is absent → `g` is
   inline; emit `g` as-is.
2. Else, fetch the payload as described by `uri` or `bufferView`.
3. Verify the hash if `hash` is present. On mismatch, treat as a fetch
   failure (go to step 6).
4. Parse the payload as a graph file (see [0002](./0002-graph-file-format.md)).
5. Substitute bindings into pointer templates (see [0003](./0003-binding-model.md)).
6. On any error: if `fallback` is set, emit `graphs[fallback]` (which
   MUST itself be inline); else emit an empty no-op graph and log a
   diagnostic.

The asset's `graph` selector (default 0) then picks which resolved
graph runs.

## `extensionsUsed` and `extensionsRequired`

`KHR_interactivity_external` SHOULD be listed in `extensionsUsed`.

It SHOULD **NOT** be listed in `extensionsRequired` if a `fallback`
inline graph exists — that's the whole point of the fallback. It MAY be
listed in `extensionsRequired` if no degraded experience is possible.

`KHR_interactivity` itself follows its own normative rules for
`extensionsRequired`.

## Worked example: mixed inline + external graphs

```json
{
  "asset": { "version": "2.0" },
  "extensionsUsed": ["KHR_interactivity", "KHR_interactivity_external"],
  "extensions": {
    "KHR_interactivity": {
      "graphs": [
        {
          "_comment": "inline fallback — minimal idle animation",
          "declarations": [{ "op": "event/onStart" }, { "op": "debug/log" }],
          "nodes": [
            { "declaration": 0, "flows": { "out": { "node": 1 } } },
            { "declaration": 1, "values": { "message": { "value": ["fallback graph running"] } } }
          ]
        },
        {
          "_comment": "external — the real product configurator",
          "nodes": [],
          "extensions": {
            "KHR_interactivity_external": {
              "uri": "logic/product-configurator.gig",
              "bindings": {
                "displayRoot": "/nodes/4",
                "swatchA": "/materials/2",
                "swatchB": "/materials/3"
              },
              "fallback": 0
            }
          }
        }
      ],
      "graph": 1
    }
  }
}
```

The `graph` selector points at the external graph. If a runtime can
resolve it, that runs; otherwise the inline fallback at index 0 runs.

An old `KHR_interactivity` loader that doesn't know
`KHR_interactivity_external`:

- Sees `graphs[0]` as a normal inline graph (runs).
- Sees `graphs[1]` as a graph with empty `nodes` (no-op).
- `graph` is 1 → it would pick the no-op. Suboptimal but loads cleanly.

A more conservative author can flip `graph` to 0 (fallback) and let new
runtimes override the selection via `KHR_interactivity_external`'s
resolver. (See [0006](./0006-compatibility-analysis.md) for the full
compatibility matrix.)

## GLB embedding

A single-file `.glb` carrying its graphs inside:

```json
"extensions": {
  "KHR_interactivity": {
    "graphs": [
      {
        "nodes": [],
        "extensions": {
          "KHR_interactivity_external": {
            "bufferView": 3,
            "mimeType": "application/gltf-interactivity+json"
          }
        }
      }
    ]
  }
}
```

`bufferViews[3]` is a range in the GLB binary chunk holding the UTF-8
bytes of the `.gig` file. This pattern matches how `KHR_texture_basisu`
and inline images already work.

## Alternative considered: extend `KHR_interactivity` directly

Instead of a sibling extension, add `uri` / `bufferView` fields to the
`graphs[]` schema in `KHR_interactivity` itself. Properties of this
alternative:

- **Pro:** No second extension to register; less boilerplate per asset.
- **Pro:** A loader that supports `KHR_interactivity` post-revision
  automatically supports externalization.
- **Con:** Couples externalization to the `KHR_interactivity` ratification
  schedule.
- **Con:** Loaders built against a pre-revision `KHR_interactivity`
  schema would see unknown fields on graph entries. Per glTF rules
  unknown properties are ignored, but the loader would then mis-execute
  the empty graph rather than skipping it.

This RFC recommends the sibling-extension approach for the first round;
once externalization is battle-tested it can be folded into a future
revision of `KHR_interactivity`.
