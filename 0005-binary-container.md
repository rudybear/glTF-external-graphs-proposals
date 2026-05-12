# 0005 — Binary Container (`.glig`) — sketch

A GLB-style chunked binary form for graph files. **This document is a
sketch only** — enough detail to decide whether the direction makes
sense, not enough to ship. The full chunk-level spec is deferred until
JSON `.gig` ships and we have real-world payloads to size against.

## Why a binary form

Three motivations, in priority order:

1. **Embed binary blobs alongside graph JSON in one file.** A graph
   that uses `audio/play` declarations referencing PCM data, or
   `math/lookupTable` declarations referencing large constant arrays,
   today has to ship side files. A chunked container packages JSON +
   bytes in one stream.
2. **Faster parse / lower size on the wire.** JSON parsing is the
   bottleneck for very large graphs (~hundreds of thousands of nodes
   from procedurally generated configurators). A binary form doesn't
   automatically fix this — the inner JSON chunk is still JSON — but
   it opens the door to a future v2 binary node table.
3. **Symmetry with `.glb`.** Authoring and runtime infrastructure for
   chunked binary glTF is already widespread. Reusing the layout
   means tooling support is mostly free.

## Layout — strawman

Identical structural skeleton to `.glb` (glTF 2.0 § 4.4.1):

```
+----------------+----------------+----------------+
| Header (12 B)  | Chunk 0        | Chunk 1 ...    |
+----------------+----------------+----------------+
```

### Header (12 bytes, little-endian)

| Field | Bytes | Value |
|---|---|---|
| `magic`   | 4 | `0x67 0x6C 0x69 0x67` = ASCII `glig` |
| `version` | 4 | uint32 = `2` (parallels GLB's version 2; v1 reserved for any future evolution that breaks chunk encoding) |
| `length`  | 4 | uint32 = total file length in bytes, including header |

### Chunk format

Identical to GLB:

| Field | Bytes |
|---|---|
| `chunkLength` | 4 — uint32 length of chunk data, padded |
| `chunkType`   | 4 — ASCII tag |
| `chunkData`   | `chunkLength` |

Chunks MUST be 4-byte aligned. JSON chunks padded with `0x20` (space);
BIN chunks padded with `0x00`.

### Chunk types

| Tag (4 ASCII) | Hex | Meaning |
|---|---|---|
| `JSON` | `4A 53 4F 4E` | Mandatory, first chunk. UTF-8 JSON: the same content as a `.gig` file body. |
| `BIN\0` | `42 49 4E 00` | Optional, at most one. Binary payload for `buffers[0]` (mirrors GLB's GLB-stored-buffer convention). |
| `JIDX` | `4A 49 44 58` | *Reserved.* Future binary node-table index for fast random access into the JSON chunk. Not in v1. |

Implementations MUST ignore chunks with unrecognised type tags
(forward-compat).

## How the JSON chunk relates to `.gig`

The JSON chunk content is byte-identical to what a `.gig` file would
contain. The only difference is that the graph file's `buffers[0]`
MAY omit `uri` to indicate the GLB-stored-buffer, exactly mirroring
glTF's convention.

So:

- **`.gig`**: pure JSON, all buffers external or `data:` URIs.
- **`.glig`**: header + JSON chunk + optional BIN chunk, with
  `buffers[0]` (if it exists) automatically backed by the BIN chunk.

A trivial transcoder converts between the two.

## MIME type and file extension

- File extension: `.glig` (glTF Interactivity Graph, binary).
- MIME: `model/gltf-interactivity-binary`.

## Embedding in a host `.glb` buffer view

`KHR_interactivity_external.bufferView` can point at a range
containing **either** `.gig` JSON bytes **or** `.glig` binary bytes.
The `mimeType` field disambiguates; if omitted, sniffing the first
four bytes for `glig` works.

This creates a perfectly hierarchical structure: a `.glb` containing
a buffer view containing a `.glig` containing its own JSON chunk
and BIN chunk. Onion-shaped but each layer is a well-known format
that existing tooling can introspect.

## Worked layout

A `door-controller.glig` carrying a 4 KB graph JSON and a 16 KB
audio clip for door creak:

```
offset | size  | content
-------|-------|--------------------------------------------
0      | 12    | header: glig | 2 | 20524
12     | 8     | chunk 0 header: 4096 | JSON
20     | 4096  | UTF-8 JSON of the graph file
4116   | 8     | chunk 1 header: 16400 | BIN\0
4124   | 16400 | PCM audio (referenced as buffers[0])
```

Total length = 12 + 8 + 4096 + 8 + 16400 = 20524 bytes, matching
`header.length`.

## Open questions deferred for full spec

- Endianness on header / chunk lengths — `.glb` mandates little-
  endian; `.glig` should match.
- Whether to allow more than one BIN chunk (mirroring how
  `EXT_meshopt_compression` and friends have flirted with multi-
  buffer layouts in GLB).
- A canonical compression scheme — out of scope for v1; can be
  layered later.
- A signing chunk type (e.g., `SIG\0`) for content-addressed
  integrity — out of scope; the `hash` field on
  `KHR_interactivity_external` covers integrity at the reference
  layer.

The recommendation is to defer the binary container until JSON
`.gig` has shipped and seen real adoption, then formalise based on
which use cases actually need the BIN chunk.
