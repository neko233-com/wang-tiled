---
name: wang-tiled
description: "Load Tiled JSON map metadata, tile layers and object groups."
---

<!-- wang-library-agent-skill:v1 -->
# wang-tiled

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-tiled`, manifest version `0.1.0`, entry `src/Tiled.wang`.
- Source revision: `62fd71fdbc67b84fc1d721b295330d8530e10ca8` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Tiled.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Tiled = { git = "https://github.com/neko233-com/wang-tiled", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Tiled;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `TileGid`, `TileLayer`, `TiledObject`

- Use TileGid bounds checking and handle missing values; consume only documented JSON map structures.

## Boundaries

- No TMX/XML, external TSX, infinite chunks or animation/terrain metadata.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Tiled.test.wang`.
- Example from repo root: `wang test tests/Tiled.test.wang --strict -j 1` and `wang test tests/Tiled.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Canonical Pascal entry `src/Tiled.wang`, current strict stock0 compiler 19f2689062bb ownership0 and focused VM/native 2/2 each. Prior source pins/receipts historical.

Use `Map.Ok/Error`; `TileGid` exact wire u32 carried in int64, `DecodeGid` lower28 and all flag bits. Invalid count/dims/noninteger GID reject, chunked/encoded unsupported. Current strict19f VM/native3/3.
