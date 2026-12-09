---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit 43482c5cc): `holdOrchReserve` in `pickorder.go` takes `exclude int`, documented in its doc comment, and its `otherAdmits` predicate skips the account numbered `exclude`.
  `SwitchAccount` passes `excluded`; `admitAndReserve`, `pickRow` and `ShowAccounts` pass 0.
- F2 (commit 056131cfb): `AccountOrder` in `accountadmit.go` reads the account file when `c.worktree.AccountDir != ""`, wrapping a failure as `claudeengine: read the Claude account file: %w`,
  and passes the order through `holdOrchReserve` with exclude 0.
  Its doc comment gains a line saying a task worktree's order holds the orch reserve.
- No test added: neither finding is a coverage gap, and no existing assertion changed, so no red-check applies.
- `lym gate test ./internal/shuttleengine/claudeengine`: tier0 failed 0, passed 1201.
  `lym loom lint-comments` reported ok before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, `AccountOverview`'s `overview.Next` (`accountverbs.go:317`) orders without the hold.
  Not a finding under the rubric: the site predates the fix, the fix did not make it worse, and the review's focus verdicts did not list it as a task pick path.
  No change made.
- Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
