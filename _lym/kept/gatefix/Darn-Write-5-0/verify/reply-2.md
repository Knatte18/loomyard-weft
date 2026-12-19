# Gate fixer reply

Fixed: `TestCheckedCallInvariant_RawSitesMarkedAndPinned` (`internal/gitrepo` had 6 raw sites, pinned at 5).

`Repo.Fetch` in `internal/gitrepo/pull.go` now runs its first git call, one-run or plain, from one marked `r.run` site.
The git commands are unchanged, and so is the pinned count.
Commit `fc3417f97`.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments --base e44be096bd7771681ae8dde963079abd6e72a105` pass.

Left: none.
