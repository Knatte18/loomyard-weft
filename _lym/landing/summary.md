# Revert the landing and fabric decision move of 77ef2fb2f

This takes commit `77ef2fb2f`, "Move landing and fabric decisions into table-tested pure functions", back out whole.
That commit was meant to cut test code, but it added about 6,100 net production lines and 3,600 net test lines.
The work is to be redone from the code as it was before.

## What changes

- `internal/landingcore` is gone, and `internal/landingshed` makes the landing decisions itself again.
- The rules that moved into `internal/fabriccore`, and the pure functions split out in `internal/pairteardown` and `internal/gitrepo`,
  are back where they were.
- The tests, docs, guard tests, allowlist entries and file length caps of that commit are back to their earlier state.
  This removes the broad flows and fixture-builder caps it added, and restores the tests it deleted or folded.

No verb is meant to behave differently.

## Design decisions

- **Three comments differ from the code before `77ef2fb2f`.**
  The restored text held comment lines past the line-length limit in `internal/gitrepo/pull.go`,
  `internal/pairteardown/claim_test.go` and `internal/pairteardown/teardown.go`.
  Each is shortened or split, with a few words changed so that the split falls at a sentence or clause end.
  Every other file is identical to `77ef2fb2f`'s first parent.
- **One mention of `internal/landingcore` stays.**
  `docs/benchmarks/test-package-cost-ranking.md` named the package before `77ef2fb2f`.
  It is a dated report, so it is left as it was.

## Merge danger

**Door:** two-way
**Blast radius:** landing
