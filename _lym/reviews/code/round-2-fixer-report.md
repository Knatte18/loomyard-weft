---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 2 fixer report

## What changed

- F1: added a bound on git-ignored writes to `internal/gaterun/doc.go` (Stray files section), `internal/gatecli/farmdoc.go` and `docs/gate-farm.md`.
  Each says that a farm run's writes to ignored paths are neither copied back nor named, and that a run on this machine leaves them in the worktree.
  Commits `7a221524e` and `4340dd133` (the second from the self-check).
  Comments and docs only, so no test was added or red-checked.
  `lym gate test --guards ./internal/gaterun ./internal/gatecli` passed before each commit.
- F2: rewrote the first bullet of `## To check by hand` in `_lym/landing/summary.md`.
  It now says the tier1 run was no passing call, names the three live-farm flows as not run by one, and gives the call that runs them.
  `lym loom validate-description` passed.
  I did not run that call.

## Self-check

- fix-code-correctness, LOW, "that stderr line" in `docs/gate-farm.md` pointed at the copied-back line: fixed.
  The sentences moved after the dropped and unknown lines and now say "any stderr line".
- fix-code-consistency, LOW, the same "that stderr line" wording: fixed (merged with the line above).
- fix-code-consistency, LOW, the bound missed a tracked file that an ignore pattern matches: fixed in all three places.
- fix-proposal, LOW, the same tracked-file gap: fixed (merged with the line above).

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

No ruling reached this round as a message or notice.
F1's `fix` key already carries ruling `arbiter-r1-9d4a99`, which the edits above carry out.
