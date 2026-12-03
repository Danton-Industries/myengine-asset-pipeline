# Contributing

**Open a small PR against `main`, get CI green on its exact head, and merge it yourself only if it is low-risk; art, rights, paid generation and releases always wait for the maintainer.** The cross-repo branch and PR workflow is MyEngine2's; this page lists only what this repo adds or does differently.

## Before you start

- `main` is the integration branch here (there is no `develop`). Start a short-lived branch from current `origin/main`.
- Check open PRs first. Finishing an existing PR beats starting a new branch, and three open implementation branches is the soft limit.
- Plan in issues, not in branches or Markdown TODO lists.

## Make the change

1. Build and run the tests from the [README](../../README.md#build-and-test).
2. For a change to the `.pak` layout, bump `PAK_FORMAT_VERSION` in `include/pak_format.h`, update [pak format](../architecture/pak-format.md) and `CHANGELOG.md`, and add reader and writer tests. Today's reader rejects anything it doesn't know, so there is no silent compatibility.
3. Open the PR with `Closes #N` or `Part of #N` on its own line and the commands you ran.

## What CI runs

All workflows are path-scoped, so a PR only runs the jobs its files touch.

| Workflow | Runs when | Checks |
| --- | --- | --- |
| `pak-sanitizers.yml` | C++ or CMake changes | Clang build with zstd off and on (10 and 11 CTests), plus a zstd ASan, UBSan and leak build |
| `source-prep.yml` | `assetprep` changes | Source manifest and staging contract |
| `atlas-prep.yml` | `atlasprep` or its guide changes | Atlas layout with pinned Pillow 12.0.0 |
| `generation-candidates.yml` | `assetgenerate` or packer changes | Mock provider, and `assetc` refusing quarantined input |
| `candidate-review.yml` | `candidate_review` or its guide changes | Contact sheet and quarantine checks |
| `openai-images-contract.yml` | OpenAI adapter changes | Request contract only. CI never makes a paid call |

A skipped workflow is not a pass. CI is also not a full release check (see below).

## Merge rule

| Change | Author may merge on green? |
| --- | --- |
| Docs, test fixtures, offline Python tools | Yes, if focused and reviewed |
| Non-visual C++ logic | Yes, with the affected tests passing |
| CI, CMake, packaging scripts | Only with independent exact-head CI and a permissions review |
| Anything that changes how art looks in a game | No. Needs a native capture and the maintainer's approval |
| New production art, asset rights, paid image generation | No. Needs the maintainer's approval |
| Security, credentials, releases, tags | No. Needs the maintainer's explicit go |

Before merging, re-fetch the PR head and checks and squash-merge with an expected-head guard. After merging, confirm GitHub shows it merged and delete the branch. Never weaken branch protection or required checks to get a merge through.

## Releasing

A tag is not a release. The current version is 1.1.0 (`project(... VERSION 1.1.0)` in `CMakeLists.txt`); no GitHub Release has been published.

1. Update the version in `CMakeLists.txt` and the `CHANGELOG.md` entry.
2. Run the full matrix by hand and record the results: Clang Release build and tests, clang-tidy (`-DENABLE_CLANG_TIDY=ON`), ASan and UBSan, an installed-consumer check (`cmake --install` to a temporary prefix, then `find_package` from it), and the MyEngine2 integration build.
3. With the maintainer's approval, create the tag and a separate GitHub Release with notes.

## Common failures

- **Configure fails downloading xxHash or BLAKE3**: no network. Point `FETCHCONTENT_SOURCE_DIR_XXHASH` and `FETCHCONTENT_SOURCE_DIR_BLAKE3` at local copies.
- **`assetc` refuses to pack**: the input folder contains `.asset-pipeline-quarantine.json`, so it holds unreviewed candidates. See [generation workflow](generation-workflow.md).
- **Atlas or review tests are missing from CTest**: Pillow isn't installed. `python3 -m pip install Pillow==12.0.0`.
