# Skip a package the cards removed in a card's gate package list

A card that removes a whole Go package kept that package in the list `lym gate test --card` runs.
The card deleted some of its files and moved the rest elsewhere, so the directory was gone.
`go test` then failed with directory not found, and no source change could clear it.

`planparser.CardPackages` now collects the directories the cards removed code from:
a Delete ref, a cover of a card, a Move source, or a Rename's old side.
Such a directory drops out of the list when both hold:

- no card writes a target into it; a Create, an edit and a Rename's new side count as a write;
- it directly holds no `.go` file in the worktree.

`internal/gatecli/doc.go` states the rule for `--card`.

## Design decisions

- A directory that still holds a `.go` file stays listed, so a Move out of a package that remains still runs its tests.
- A directory a card both deletes from and writes a new file into stays listed.
  A package a card should have written but did not still reaches `go test`, which reports the missing directory as before.
- The removal test reads the cards given, not the whole plan, so a gate over some cards judges only what those cards did.

## To check by hand

- A directory the cards both remove from and write into must stay listed.
  `writtenTo` in `CardPackages` guards this for a write by a card in the same call.
  Check that a directory written only by a card outside the given cards is not wrongly dropped from the list.
- The new rows of `TestCardPackages` in `internal/planparser/cardpackages_test.go` were not run by hand here.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
