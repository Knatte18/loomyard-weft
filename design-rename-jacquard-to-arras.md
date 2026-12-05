# Rename the jacquard recipe to arras

`rename-jacquard-to-arras` · Task · enhancement, shed, loom, config, heddle, docs

Depends on: [`area-enabled-switch`](design-area-enabled-switch.md), [`farm-ssh-without-root`](design-farm-ssh-without-root.md)

## Seen (operator, 2026-12-05)

The recipe name `jacquard` is heavy to type, in chat, on the board and in verbs.
The name `arras` is free: the retired arras recipe is removed from the repository.

## Decision (operator, 2026-12-05)

- Rename the `jacquard` recipe to `arras`: the recipe name, its config keys such as `jacquard.implementer`,
  its code identifiers, files, specs, stencils, skills, docs and the heddle glossary.
- The rename is mechanical and nothing else: identifiers through `gopls rename`, files through `git mv`,
  and text through a plain replace of the whole word in each file.
  No logic changes, no rewording beyond the name, no cleanup on the way.
- The tests pass after the rename: run `lym gate test --upto 2` before the change is done.
- It runs alone: it waits on every run in flight, and every task released after it waits on it.

## Before the rename

Find whether anything still reads `arras` for the retired recipe, such as old run records or config,
and how a stored `recipe: jacquard` on a board entry or in a hub's config carries over;
a stored value is read under both names until the next release, or migrated by the same change.
`arras-remove` landed the reinterpretation `profiles-arras-dropped`, which drops every `arras` profile block and `defaults.arras`,
and a hub records it as applied once:
check that a hub that has not applied it yet cannot drop the profile blocks the rename puts under `arras`.
