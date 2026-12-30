# wang-tiled

English | [简体中文](README-CN.md)

Tiled JSON map loader in pure Wang for 2D engines and editors.

- Reads map metadata (`width`, `height`, `tilewidth`, `tileheight`, `orientation`, `infinite`).
- Parses `tilelayer` data arrays into `List<int32>` GIDs and `objectgroup` objects (`id`, `name`, `type` or Tiled 1.9 `class`, `x`, `y`, `width`, `height`, `point`).
- `TileGid` bounds-checks tile coordinates and missing data, returning `-1` instead of crashing; missing fields use safe defaults.

Limits: JSON tile arrays only (no TMX/XML, no external `.tsx` tilesets, no chunked infinite maps, no animation/terrain metadata).

Canonical Pascal entry `src/Tiled.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 2/2 each. Prior source pins/receipts historical.

Checked finite tile layers: `Map.Ok/Error`, exact nonnegative integer dimensions and full actual data count before index arithmetic, reject float/negative/out-of-u32 GIDs and unsupported chunked/encoded tile layers. `TileGid` returns the raw unsigned32 value in int64, or -1 invalid; `DecodeGid` reports lower28-bit ID and all four flags (horizontal, vertical, diagonal/hex60, hex120). Caller decides orientation semantics. Virtual huge dimensions rejected without allocating tiles. Current strict19f VM/native3/3. No full infinite/chunked/encoded Tiled support.
