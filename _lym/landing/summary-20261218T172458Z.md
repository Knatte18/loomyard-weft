# Leave out a card package that a later card removes

`planparser.CardPackages` picks the Go packages for a test run scoped to plan cards.
It kept a directory that one card writes and a later card in the same set deletes or moves away.
That covers an extensionless file such as `x/record#`, edited and then deleted, and a Go directory written and then removed.
By test time the path is gone from disk, so `go test` got a `./<path>` argument that names nothing.

A directory now drops out when two things hold, whatever the cards write to it:
it is missing from the worktree,
and a card numbered after the one that targets it removes it through a Delete, a Rename's old side or a Move source.
A removed file accounts for the directory it lies in.
A removed directory or package accounts for itself and every directory below it.
A removed member never accounts for a directory.

## Design decisions

- **Missing on disk is required.**
  A card's verify can run a card-scoped test run before later cards in the set have run.
  At that point a directory a later card will remove is still on disk, and it stays listed and tested.
  The rule only drops an argument `go test` could not run anyway,
  so it is safe whichever named cards have already run.
- **Later means a higher card number,** not a later position among the ids passed in,
  since the ids can come in any order.
- `internal/gatecli`'s package doc now notes the rule alongside the existing removed-package rule.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
