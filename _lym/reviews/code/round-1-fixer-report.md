---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- F1 (`internal/landingshed/fixerrun.go`, doc comment of `fixerRun.run`): replaced the claim that the landing gate judged every held commit with the proposed per-end statement.
  The proposed sentence is broken at its comma onto two lines, to stay within the line limit; its words are unchanged.
- F3 (`internal/landingshed/fixerrun.go`): the task head is read only when the remote ref still has a tip, and the `taskHead` field comment says so.
- F2 (`internal/landingshed/fixerrun_test.go`): added the `headErr` fixture field and the subtest `a failing task head read over a moved remote tip is returned as an error`.

Commits:

- `713ba2a6a`: F1 and F3, which share a file.
- `409ec48b8`: F2.

Verification: `lym gate test ./internal/landingshed` passed on the tree holding all three fixes (tier0: 888 discovered, 884 passed, 0 failed, 4 skipped).

## Self-check

No fork raised a finding, and every fork returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
