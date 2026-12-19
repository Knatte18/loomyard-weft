---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report — code review round 2

## Changes

- F1, `internal/dobbyengine/reexechold.go`: the `reexecHoldBound` and `holdsPassesForReexec` doc comments say each hold lasts the bound at most, and that a tick that does not read the binary replaced ends it and the next replaced reading starts a fresh bound.
  No hold logic changed.
- F1, `internal/dobbyengine/doc.go`: the binary-check bullet says the same in its two lines, so the file stays at its length.
- F1, `internal/dobbyengine/passes_test.go`: the five-minute hold subtest now reads the binary unreplaced for one tick 4m10s into the hold.
  It asserts the run's next pass spawns on that tick, that a fresh hold then stands a full five minutes, and the four log lines.
  The subtest is renamed to match.
- F1 and F2, `_lym/landing/summary.md`: the hold sentence says each hold lasts five minutes at most and what restarts it, and "Why five minutes" says the figures cover one morning of 2026-12-19.
  `lym loom validate-description` passes.

Red-check: with the line that zeroes `reexecHeldSince` on an unreplaced reading removed, `TestDrivePasses_ExitHandling` failed in the hold subtest at "passes after the fresh hold stood 4m10s", with three passes where two were wanted.
The line is restored and the tree was clean against the commit.

`lym gate test --guards ./internal/dobbyengine` passed on the final tree.
Commits: `7a61fb3db` and `dc7491250`.

## Self-check

- fix-code-correctness, LOW, `doc.go` no longer said passes start again at the bound: fixed as proposed.
- fix-code-consistency, LOW, the same `doc.go` wording: fixed with my own two-line wording.
- fix-proposal, LOW, the same `doc.go` wording: fixed as proposed.
- fix-proposal, LOW, the subtest name and one failure message said "read unchanged" where the row stands for any unreplaced reading: fixed as proposed.
  Only the name and the message changed, so no new red-check.

## Disputed

## Deferred

## Handed to the parent

## Rulings
