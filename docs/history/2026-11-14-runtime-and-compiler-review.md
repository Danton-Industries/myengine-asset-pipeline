# Runtime and compiler review, 14 November 2026

> Historical record from 2026-11-14. Not maintained; see [pak format](../architecture/pak-format.md) and [contributing](../guides/contributing.md) for the current state. Moved here from the README and the old `CI_RELEASE.md` on 2026-12-03 without changing what it says.

## Runtime and compiler review (2026-11-14)

Pack parsing checks header/entry sizes, overflow-safe offsets, payload bounds,
raw/stored size consistency, supported compression and unique IDs independently
of optional hash verification. `Load` and `LoadTo` share bounded decoding; truncated
or trailing zstd streams fail without a no-progress loop. Empty assets have valid
BLAKE3 hashes, including compressed empty frames. The implementation supports
little-endian hosts; the wire format has not changed.

The CLI sorts exact case-preserving keys before packing. Its versioned cache
includes compression policy and the output digest, so option changes or corrupted
outputs force rebuilding. Output and cache files inside the input directory are
excluded. A private temporary pack replaces the output only after successful
writing. Python 3, when available, enables six CLI regression scenarios in CTest.
The pack safety suite covers malformed lengths, empty assets, truncated frames,
trailing bytes and unknown-content-size zstd frames.

## Review validation — 2026-11-14

- Standalone Clang Debug/Werror: 11 CTest suites pass, including six Python CLI scenarios.
- AddressSanitizer + UndefinedBehaviorSanitizer + leak detection: all 11 suites pass.
- Without zstd: all 10 applicable suites pass, including failed-compression output preservation.
- The six new CLI scenarios each fail against the preceding implementation.
- Installed-package consumer and engine integration are checked before publication.

The source uses little-endian wire structs. Windows replacement uses the native
replace-existing operation; Windows compilation/runtime were not exercised here.
No version bump or release tag is implied by committing and pushing these changes.
