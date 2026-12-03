## Fixed

- `internal/testkit/tmuxrec/tmuxrec.go:203`, wrapped comment break on `Save`:
  the comment is now one sentence per line.
  Committed as `c1f7713e4` (`fix: break the comment on a failed recording save at sentence boundaries`).
  `lym gate test --gate darn-write` then exited 0, with no failed tests in the tiers it ran (one skipped in tier1).

## Left

Nothing.
