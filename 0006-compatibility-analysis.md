# 0006 — Compatibility Analysis

How this proposal interacts with existing and future glTF loaders.

## The four loader classes

| Class | Knows core glTF 2.0 | Knows `KHR_interactivity` | Knows `KHR_interactivity_external` |
|---|---|---|---|
| L0 | ✓ | ✗ | ✗ |
| L1 | ✓ | ✓ | ✗ |
| L2 | ✓ | ✓ | ✓ |
| L3 | ✓ (future glTF 2.x with `KHR_interactivity` folded in) | implied | implied |

L0 is the bulk of today's runtimes (three.js viewers, model previewers,
DCC importers). L1 is current/early-2026 `KHR_interactivity`
implementations (Babylon.js, Needle, glTF Sample Viewer once it lands).
L2 is the target of this RFC. L3 is where the WG might fold this in.

## Compatibility matrix

For each loader class, the table below records what happens with an
asset authored per this RFC.

### Asset with one external graph and no inline fallback

```json
"extensionsUsed": ["KHR_interactivity", "KHR_interactivity_external"],
"extensions": {
  "KHR_interactivity": {
    "graphs": [
      { "nodes": [], "extensions": { "KHR_interactivity_external": { "uri": "g.gig" } } }
    ],
    "graph": 0
  }
}
```

| Loader | Behaviour | Status |
|---|---|---|
| L0 | Sees only core glTF. `extensions` is ignored. Asset renders fully as static geometry. | ✓ graceful |
| L1 | Parses `KHR_interactivity`. Sees `graphs[0]` as an empty graph (the inline body is empty). Ignores `extensions.KHR_interactivity_external` on the graph entry per the unknown-extension rule. Graph runs and does nothing. Asset renders. | ✓ graceful (no behavior) |
| L2 | Fetches `g.gig`, resolves bindings, runs the graph. | ✓ full behavior |

The key invariant for L1 graceful degradation is that the inline graph
body is **valid and empty**. The empty arrays default to empty per the
parent spec.

### Asset with external graph + inline fallback

```json
"graphs": [
  { "declarations": [...], "nodes": [...] },
  {
    "nodes": [],
    "extensions": { "KHR_interactivity_external": { "uri": "g.gig", "fallback": 0 } }
  }
],
"graph": 1
```

| Loader | Behaviour |
|---|---|
| L0 | Static asset. ✓ |
| L1 | Parses both graphs. `graph` selector says 1 → no-op empty graph runs. Suboptimal — author may want to flip `graph` to 0 to give L1 the fallback. |
| L2 | Resolves external graph, executes. |

**Authoring recommendation.** If wide L1 reach matters, set `graph` to
the inline fallback index, not the external one. L2 loaders MUST
treat the `KHR_interactivity_external` reference as overriding the
host's `graph` selector when resolution succeeds, so they still pick
the external graph by default. The exact override rule:

> **L2 default-selection override.** A loader that resolves
> `KHR_interactivity_external` SHOULD prefer the external graph over
> the host's `graph` index when both:
> - `graphs[host.graph]` has no `KHR_interactivity_external` extension
>   (i.e., it's the inline fallback), and
> - exactly one entry in `graphs[]` does have
>   `KHR_interactivity_external` and resolved successfully.
>
> If the asset has multiple external graphs, the host's `graph`
> selector is used as-is.

This keeps the L1 fallback running on old loaders and the real graph
running on new loaders, without forcing the author to maintain two
selectors.

### Asset using `extensionsRequired`

```json
"extensionsRequired": ["KHR_interactivity_external"]
```

| Loader | Behaviour |
|---|---|
| L0 | Sees an unknown required extension. Per glTF 2.0 § 3.7.2, refuses to load. ✓ correct — author asked for hard requirement. |
| L1 | Same — refuses to load. |
| L2 | Loads. |

Use `extensionsRequired` only when the asset is meaningless without
its behavior (an interactive game level, a configurator that exists
only as a tool). Don't use it when a static fallback is acceptable.

## Forward compatibility

Three vectors of future evolution to keep open:

### V1. New chunk types in `.glig`

Already handled by the chunk-tag-ignore rule (see [0005](./0005-binary-container.md)).

### V2. New binding kinds

The current RFC defines `"ref"` and `"path-tail"` binding kinds. Adding
a new kind (e.g., `"int"` for direct integer substitution into an
`[index]` socket) is additive — old resolvers that don't recognize
the kind reject the graph file (per § Validation in
[0002](./0002-graph-file-format.md)), which is the correct failure
mode.

### V3. Folding into `KHR_interactivity` proper

Once `KHR_interactivity_external` is battle-tested, a future revision
of `KHR_interactivity` could absorb it: graph entries gain a `uri` /
`bufferView` field directly, the sibling extension is sunset. Migration
is mechanical — a one-line rewrite per graph entry.

To make this future easy, the field names chosen here (`uri`,
`bufferView`, `byteOffset`, `byteLength`, `mimeType`) are the same
ones the parent spec would use if it grew the feature natively. No
gratuitous bikeshedding.

### V4. New built-in operations and declaration extensions

Handled by the parent spec's existing no-op-on-unknown-declaration
rule. No change needed.

## Risks and how this RFC mitigates them

| Risk | Mitigation |
|---|---|
| L1 loaders silently run a no-op graph and the user wonders why "nothing happens" | Authoring guide SHOULD recommend an inline fallback graph that, at minimum, calls `debug/log` with a "this asset requires interactivity v2" message. |
| External graph file URIs break (404, dead CDN) | `fallback` field on the external reference. Authors SHOULD use it. Hash field allows offline cache reuse. |
| External graph file hash drift (file edited in place) | `hash` field enables loaders to detect and reject. Optional — content-addressed deployments can rely on it; mutable-URL deployments can omit it. |
| Author bakes the wrong bindings (e.g., `door → /nodes/3` when it should be `/nodes/12`) | Validators SHOULD check that every host binding value resolves to a valid JSON Pointer location in the host glTF. Glaring authoring error, not a runtime crash. |
| Cyclic imports between graph files | Detected by the resolver per [0004 § Import resolution order](./0004-multi-graph-composition.md). Reject with diagnostic. |
| Schema evolution of the graph file itself | `asset.version` + `asset.minVersion` in the file. Same pattern glTF uses. |

## Open questions

These are things this draft makes a choice on but the WG might want to
revisit.

### Q1. Event-id remapping in bindings

Should the host glTF be allowed to rename a graph's custom events
(see [0003 § Custom event bindings](./0003-binding-model.md))? The
current draft says "not in v1" but acknowledges the need. Arguments
both ways:

- For: enables a graph library to use generic names (`onSelect`,
  `onActivate`) while the host glTF binds them into application-
  specific events.
- Against: events are string-based already; the application can do
  the renaming itself when it subscribes. Adds complexity for
  marginal gain.

### Q2. Whether `KHR_interactivity_external` MAY appear on more than the asset-root attachment

Today's `KHR_interactivity` attaches only at asset root. Should
`KHR_interactivity_external` follow suit, or be allowed at scene /
node level for "this scene's behavior is in this external graph"
authoring patterns?

Recommendation: v1 ships asset-root only, matching parent. Re-
evaluate if scene-/node-level extension placement is added to
`KHR_interactivity` in a future revision.

### Q3. Inline-only graphs declared in `extensionsUsed`

Should an asset that uses ONLY external graphs still need to declare
`KHR_interactivity` in `extensionsUsed`? Yes — the inline empty
graph object is itself a `KHR_interactivity` graph, and the resolved
external graph runs in a `KHR_interactivity` runtime. The
dependency is real, not just nominal.

### Q4. Whether to add a `subresourceIntegrity` field

Mirroring HTML's `integrity=` attribute. The current `hash` field
basically is this. Question is whether to formalise it under that
name for closer alignment with web conventions. No strong opinion;
the field's structure (algorithm + hex value) is already SRI-shaped.
