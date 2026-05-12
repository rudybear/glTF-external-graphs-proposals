# 0003 — Binding Model

How an external graph addresses host-glTF resources without being
hard-coded to one specific asset.

## The problem

`KHR_interactivity` references host resources through JSON Pointer
strings: `/nodes/12/rotation`, `/materials/3/emissiveFactor`,
`/animations/0/extensions/KHR_interactivity/maxTime`, etc. The pointers
are correct in exactly one host glTF — the one the indices happen to
match. The moment the same graph wants to run on a sibling asset (a
different door, a different car, a different room), every numeric
index has to be rewritten.

The current spec offers `{name}` ref-typed input value sockets — these
are JSON Pointer string values supplied by another graph node. That's
fine for *intra-graph* indirection, but it doesn't help with
*cross-asset reuse*: nothing supplies that ref socket value in a way
that's portable between host glTFs.

## The proposal: host-supplied bindings + `{$name}` substitution

Two additions, both fully additive:

1. **Graph file declares its required bindings** in a `bindings[]`
   array at the file level (see
   [0002-graph-file-format.md § bindings](./0002-graph-file-format.md)).

2. **Host glTF supplies values** via the `bindings` object on the
   `KHR_interactivity_external` reference (see
   [0001-storage-mechanism.md § bindings](./0001-storage-mechanism.md)).

3. **Pointer templates extend with `{$name}`** — a third placeholder
   form, distinguished from `[name]` (integer socket) and `{name}` (ref
   socket) by the leading `$`. At resolve time the host's binding
   string is **textually substituted** into the pointer, producing a
   normal JSON Pointer for the runtime.

## Substitution example

**Graph file** (`door-controller.gig`):

```json
{
  "bindings": [
    { "name": "door",   "kind": "ref" },
    { "name": "handle", "kind": "ref" }
  ],
  "graph": {
    "declarations": [
      { "op": "pointer/interpolate" }
    ],
    "nodes": [
      {
        "declaration": 0,
        "configuration": { "pointer": { "value": ["/nodes/{$door}/rotation"] } }
      }
    ]
  }
}
```

**Host glTF**:

```json
"graphs": [
  {
    "nodes": [],
    "extensions": {
      "KHR_interactivity_external": {
        "uri": "door-controller.gig",
        "bindings": {
          "door":   "/nodes/12",
          "handle": "/nodes/13"
        }
      }
    }
  }
]
```

After resolution the pointer template inside the runtime graph is the
plain string `/nodes/12/rotation`. No special-casing in the executor —
substitution happens once at load time.

## Sibling asset, same graph

```json
"graphs": [
  {
    "nodes": [],
    "extensions": {
      "KHR_interactivity_external": {
        "uri": "door-controller.gig",
        "bindings": {
          "door":   "/nodes/47",
          "handle": "/nodes/48"
        }
      }
    }
  }
]
```

Same external file. Different bindings. Same behavior on a different
asset.

## Substitution rules

- Bindings are resolved **before** the graph is handed to the runtime;
  the runtime never sees `{$name}` placeholders.
- Each binding value MUST be a syntactically valid JSON Pointer
  (RFC 6901) including the leading `/`. The leading `/` is included
  literally in the substitution, so an authoring tool that writes
  `/nodes/{$door}/rotation` and a binding of `/nodes/12` produces
  `/nodes//nodes/12/rotation` — wrong. **Authoring rule:** use
  `{$door}/rotation` (no leading slash) when the binding already
  carries the path.
- Equivalently: the graph file MUST pick one of two conventions for
  each binding, and the choice MUST be reflected in the `bindings[]`
  declaration. We define two `kind` values:
  - `"ref"` — binding value is the full pointer including leading
    `/`. Pointer-template usage: `{$name}/rotation`.
  - `"path-tail"` — binding value is a path segment, no leading `/`.
    Pointer-template usage: `/nodes/{$name}/rotation`. This is what
    you'd use if you wanted to bind just a node index *string*
    rather than a full pointer. Rarely needed; included for
    completeness.
- The resolver MUST emit a diagnostic if a binding is used in a
  template but not supplied by the host (treat as resolution failure
  per [0001 § Resolution algorithm](./0001-storage-mechanism.md)).
- Bindings supplied by the host but not declared by the graph file
  SHOULD be ignored with a warning (forward-compat with future graphs
  that add new bindings).

## Interaction with `{name}` ref sockets

`{name}` ref sockets continue to work exactly as in the parent spec —
they are dynamic values flowing through the graph and are resolved at
*execution* time, not at *load* time. `{$name}` bindings are
complementary: they handle the **static, per-asset** indirection
(which thing in the host am I bound to), while `{name}` sockets
handle the **dynamic, per-tick** indirection (which thing am I
pointing at *right now*).

A real graph uses both, and they don't collide because the `$` sigil
makes them syntactically distinct.

## Bindings into more than nodes

The binding value is *any* JSON Pointer, so the model covers any
host resource the spec exposes:

| Logical binding | Host value example | Used as |
|---|---|---|
| `displayRoot` | `/nodes/4` | `{$displayRoot}/translation` |
| `swatchA` | `/materials/2` | `{$swatchA}/pbrMetallicRoughness/baseColorFactor` |
| `openAnim` | `/animations/3` | `{$openAnim}/extensions/KHR_interactivity/playhead` |
| `accent` | `/extensions/KHR_lights_punctual/lights/1` | `{$accent}/color` |

No new resolution paths — just the existing JSON Pointer machinery,
parameterised at load time.

## Custom event bindings (next iteration)

Event identifiers are also a cross-asset reuse pain point: a graph
file that emits a `"productSelected"` event must agree with the host
runtime's subscription. This RFC doesn't mandate event-name remapping
in v1 (the current spec is already string-based, which is reuse-
friendly), but the `bindings` object is the natural place to add it:

```json
"bindings": {
  "door": "/nodes/12",
  "$event:productSelected": "appProductSelected"
}
```

A `$event:` prefix in the binding key signals an event-id remap, and
the resolver rewrites `events[].id` accordingly. **This is an open
question — see [0006-compatibility-analysis.md § Open questions](./0006-compatibility-analysis.md).**

## Determinism

Binding substitution is a pure string-rewrite over the parsed JSON.
The same graph file + same bindings always produces the same resolved
graph, by construction. This matters for caching: a resolver MAY
content-hash `(graph file bytes, bindings JSON canonicalized)` and
key its in-memory cache on that hash, so the same `(file, bindings)`
pair across multiple asset loads produces a single shared executable
graph.
