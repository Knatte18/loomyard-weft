# Leave a package the cards removed out of a card's gate packages

A card that removes a whole Go package, deleting its files and moving one of them to another package, kept that package in the list `lym gate test --card` runs.
`planparser.CardPackages` counts a Move group's ref, which names the move's source, as a written target that names Go source,
so the emptied directory stayed in the list and the card's verify failed with directory not found however the code was written.

`CardPackages` now collects the directories that hold a removed ref of the cards: a Delete ref, a Move source or a Rename's old side.
Such a directory drops out of the list when it is gone from the worktree.

## Design decisions

- A directory is left out only when the cards removed something from it and it is absent on disk.
  A package a card should create but did not still reaches `go test`, which then reports the missing directory as before.
- A Move source whose directory still exists stays in the list, since the package that remains there still needs its tests run.

## Tests

`TestCardPackages` gains two rows:
a package the cards delete from and move out of, absent from the worktree, yields no packages;
a package the cards move a file out of, still present, stays listed.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
