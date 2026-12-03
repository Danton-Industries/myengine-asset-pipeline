# Documentation

**Every maintained doc in this repo is linked from this page; pick the section that matches your question.** Build and usage basics are in the [README](../README.md).

## How it works today (architecture)

- [The .pak format and runtime](architecture/pak-format.md): file layout, hashes, the `PakMount` API and the rules a format change must follow.

## How to do something (guides)

- [Contributing](guides/contributing.md): branches, CI, the merge rule and releasing.
- [Stage reviewed artwork](guides/source-workflow.md): `assetprep`, the manifest and provenance.
- [Build sprite atlases](guides/atlas-workflow.md): `atlasprep`.
- [Generate candidate art safely](guides/generation-workflow.md): `assetgenerate` and quarantine.
- [Review generated candidates](guides/candidate-review.md): contact sheets.
- [Create the first real assets](guides/creating-real-assets.md): ChatGPT imports and the opt-in paid API.

## What's next

- [Roadmap](roadmap.md)
- [Changelog](../CHANGELOG.md)

## History

Dated records, kept as written and not maintained.

- [Runtime and compiler review, 14 November 2026](history/2026-11-14-runtime-and-compiler-review.md)

## Writing docs here

The same layout is used in all four MyEngine repos:

| Folder | Answers | Rule |
| --- | --- | --- |
| `design/` | What are we building and why? | Approved by the maintainer, with the date at the top |
| `architecture/` | How does it work today? | Describes current code, says which commit it was checked against |
| `guides/` | How do I do X? | Goal, steps, how to check it worked, common failures |
| `history/` | What happened? | File name starts with the date; never updated afterwards |
| `roadmap.md` | What's next? | One screen, each line links its issue |

Open each doc and each section with its point in one bold sentence. Keep sentences short, use numbers and names instead of adjectives, and link the code or issue a claim comes from. Status words are **Functional** (on and used today), **Experimental** (exists behind an opt-in) and **Missing**. Add a new doc to this page in the same PR.
