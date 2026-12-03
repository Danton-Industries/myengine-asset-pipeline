# The .pak format and runtime

**A `.pak` is one file holding many assets: a 64-byte header, the asset bytes back to back, then a table of contents with one 64-byte entry per asset.** `assetc` writes it and `asset_runtime` reads it. There is exactly one version today, version 1, and the reader rejects anything else.

Checked against `main` at `a0c07ad` on 2026-12-03 (`include/pak_format.h`, `include/asset_runtime.h`, `src/pak_writer.cpp`, `src/pak_reader.cpp`).

## Where the code lives

| Part | Files |
| --- | --- |
| Wire structs and constants | `include/pak_format.h` |
| Runtime API (`PakMount`) | `include/asset_runtime.h`, `src/pak_reader.cpp` |
| Writer and packer CLI | `src/pak_writer.cpp`, `tools/assetc/` |
| Hashes | `include/xxhash64.h` (asset IDs), BLAKE3 (content hashes) |
| Tests | `tests/pak_*.cpp`, `tests/test_assetc.py` |

## Layout

```text
[Header 64 B][Blob A][Blob B][Blob C][TOC entry A 64 B][TOC entry B 64 B][TOC entry C 64 B]
```

All integers are little-endian. The header points at the table of contents (TOC), and each TOC entry points back at its blob.

### Header (`PakHeaderWire`, 64 bytes)

| Field | Type | Value |
| --- | --- | --- |
| `magic` | 8 bytes | `MYPAK` then bytes `00 00 01` |
| `format_version` | uint32 | `1` |
| `header_size` | uint32 | `64` |
| `toc_offset` | uint64 | Where the TOC starts; at least 64, even for an empty pack |
| `toc_count` | uint32 | Number of assets; zero is allowed |
| `toc_entry_size` | uint32 | `64` |
| `toc_hash` | 16 bytes | BLAKE3-128 of the raw TOC bytes, always written |
| `reserved` | 16 bytes | Zero |

### TOC entry (`PakTocEntryWire`, 64 bytes)

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | uint64 | Asset ID: XXH64 (seed 0) of the asset's path key |
| `type`, `type_version` | uint16 each | Project-defined asset type and its layout version |
| `flags` | uint32 | `Encrypted` (bit 0), `Streamable` (bit 1), or zero |
| `compression` | uint8 | `0` none, `1` zstd |
| `reserved0` | 3 bytes | Zero |
| `data_offset` | uint64 | Where the blob starts |
| `stored_size` | uint64 | Bytes on disk (compressed size if compressed) |
| `raw_size` | uint64 | Bytes after decompression; 0 for an empty asset |
| `content_hash` | 16 bytes | BLAKE3-128 of the raw bytes |
| `reserved1` | 4 bytes | Zero |

**Example.** Packing a folder with `textures/stone.png` gives one entry whose `id` is `XxHash64("textures/stone.png")`. Rename the file to `textures/Stone.png` and the ID changes, because keys are case-preserving.

## Runtime API

- `PakMount::Open(path, error, verify_toc_hash)` returns a mount, or `nullptr` with `error` set.
- `Has(id)` and `GetInfo(id)` answer from the TOC without reading the blob.
- `Load(id, error, verify_content_hash)` returns the asset bytes.
- `LoadTo(id, buffer, ...)` decodes into a buffer the caller owns, and fails with `BufferTooSmall` if it doesn't fit.

## Rules a change must keep

- **The reader checks structure even with hashing off.** Header and entry sizes, offsets without overflow, blob bounds, raw versus stored sizes, known compression values and unique IDs are always checked. `verify_toc_hash=false` skips only the digest.
- **Version 1 is exact.** An unknown `format_version`, `header_size` or `toc_entry_size` is rejected, not skipped over. Appending a field is a breaking change.
- **A new layout is a new version.** Bump `PAK_FORMAT_VERSION`, write explicit accept and reject rules in both reader and writer, and add tests.
- **Decoding is bounded.** Truncated or trailing zstd data fails cleanly instead of looping.

## Status

| Capability | Status |
| --- | --- |
| Pack, load, hash checks, optional zstd per asset | Functional |
| `LoadTo` into caller buffers | Functional |
| Installed CMake package (`find_package`) | Functional |
| Big-endian hosts | Missing. The structs are read in native memory order |
| `Encrypted` and `Streamable` flags | Missing. The bits are defined, nothing acts on them |
| Reading future format versions | Missing by design |

## Known limits

- Little-endian hosts only; Windows builds have never been exercised.
- The asset `type` values are defined by each game, not by this repo.
