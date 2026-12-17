---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

- **F1**, commit `06c338fd6`, `internal/creelcli/smoke_broker_hostruns_test.go`:
  the refused continue over a conflict is back in `AConflictIsStagedAndContinued`,
  the remaining continue checks `"committed":true`, and the doc comment of `checkGatedKindsRunOnTheHost` names the refused continue.
  The clean merge-in stays dropped.
  Red check: with `tented.go` printing no `Conflicts` for a failed step and `Committed: false` for a finished one,
  `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` failed in tier2 on both assertions
  (`tented continue over a conflict = 1 ... want a refusal listing conflict.txt as unresolved` and `want it committed`).
  `tented.go` was restored and `git diff` was empty.
- **F3**, `_lym/landing/summary.md` (not committed by this round):
  removed "and keeps every assertion", rewrote the `internal/creelcli` bullet to match the test,
  and replaced that package's measured time with the range of the runs on the fixed test.
  `lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW (the `internal/creelcli` time was the fastest of three runs): fixed, the cell now reads 45–54 s.

## Disputed

None.

## Deferred

None.

## Rulings

None.
