# Clean up the sandbox repositories, best as one

`sandbox-repos-merge` · Note · feature, testkit

Depends on: [`hub-several-languages`](design-hub-several-languages.md)

## Operator decision (2026-12-25)

Clean up the sandbox repositories, and preferably merge them into one.

## What exists

- `lyt`, repository `lym-test`: general trials.
- `cs`, repository `lym-csharp`: C# trials.
- `pyt`, repository `lym-python`, and `ts`, repository `lym-typescript`: named as trial hubs of their languages; not checked.
- `sbone`, repository `lym-sandbox-onerepo`: trials of the layout with one repository.
- `sbund-sandbox`, `lym-typescript-src` and `trialsb-src` under `~/Code`: folders with no hub, whose use and owner are not checked.

## To find out first

- Which of these are still used, by which trials, tasks and documents.
- How the merged hub uses the support for several languages that `hub-several-languages` brings.
- Whether the one-repository layout can share a hub with the others, or must stay its own.
- What a merge would do to trials that need a small, clean repository of one language.

Look through each folder and ask the operator before anything is deleted, on this machine or on GitHub.
