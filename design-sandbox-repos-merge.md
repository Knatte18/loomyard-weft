# Merge the sandbox repositories into one with every language, sbone apart

`sandbox-repos-merge` · Note · feature, testkit

Depends on: [`hub-several-languages`](design-hub-several-languages.md)

## Operator decisions (2026-12-25 and 2026-12-26)

- Clean up the sandbox repositories.
- `sbone`, repository `lym-sandbox-onerepo`, stays a sandbox of its own.
  It is the only hub whose code and lym's own records share one repository, and that choice belongs to the whole hub.
- The rest merge into one shared sandbox repository that holds every language lym supports.
- `sbone` is renamed to the shortname `mono`, since `sbone` reads as "s-bone". It is done as part of this work, and until then the hub keeps its name.

## What exists

- `lyt`, repository `lym-test`: general trials.
- `cs`, repository `lym-csharp`: C# trials.
- `pyt`, repository `lym-python`, and `ts`, repository `lym-typescript`: named as trial hubs of their languages; not checked.
- `sbund-sandbox`, `lym-typescript-src` and `trialsb-src` under `~/Code`: folders with no hub, whose use and owner are not checked.

## To find out first

- Which of these are still used, by which trials, tasks and documents.
- How the shared hub is laid out: languages in separate folders and at least two mixed in one, so both cases of `hub-several-languages` are tried.
- What the merge does to trials that need a small, clean repository of one language.
- Whether the shared hub keeps an anchor below the repository's root, as `cs` has with `dotnet`, so that case is still tried somewhere.
- How `sbone` gets its new shortname: `lym fabric shortname` refuses to change a recorded one, so the hub is likely set up anew.
  Then change the name in `creel.sandbox_hubs` of the loomyard hub and in its orch rules.

Look through each folder and ask the operator before anything is deleted, on this machine or on GitHub.
