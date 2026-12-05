# Rename the jacquard recipe to arras

`rename-jacquard-to-arras` · Note · enhancement, shed, loom, config, heddle, docs

Depends on: [`arras-remove`](design-arras-remove.md)

## Seen (operator, 2026-12-05)

The recipe name `jacquard` is heavy to type, in chat, on the board and in verbs.
The name `arras` is free: that recipe is retired.

## Idea

Rename the `jacquard` recipe to `arras`: the recipe name, its config keys such as `jacquard.implementer`,
its code identifiers, files, specs, docs, the heddle glossary and the nickname "jacq".
Find first whether anything still reads `arras` for the retired recipe, such as old run records or config,
and how a stored `recipe: jacquard` on a board entry carries over.

As board-policy says, the rename runs as a task of its own: mechanical, by script, nothing else in it,
and alone, with no other run in flight.
