---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed clause puts every in-process git-dir write under git's lock file, but the moved-worktree registration takes none (internal/gitrepo/worktreewrites.go:109), so the clause limits the lock to ref and config writes, and the PATTERN.md index line says the same."
---

# Fixer report, round 1

## Changes

- **F1** (`internal/gitrepo/trackingwrites.go`): the in-process ref write declines a sha that is not 40 lower-case hex, so git writes it.
  The redundant `validSHA` check is gone from that guard.
- **F2** (`pattern/PATTERN-gitrepo-client-boundary.md`): the pinning sentence is back with the read bullets, ahead of the write bullets.
- **F4** (`internal/gitrepo/trackingwrites.go`): when the reflog entry is written and closing the file then fails,
  `updateTrackingRefInProcess` returns that error and does not fall back to git, so the move is logged once.
  This is the second of the two changes the finding offers.
- **F5** (fixed differently; `pattern/PATTERN-gitrepo-client-boundary.md`, `PATTERN.md`): the background summary names in-process git-dir writes, with the lock limited to ref and config writes.
- **Self-check** (`internal/gitrepo/trackingwrites.go`): the old value read from the loose ref or `packed-refs` must also be lower case, else the write is left to git.
  A `packed-refs` line whose name is not 40 characters now declines too.

No test was added or changed, so none was red-checked.
No test drives the upper-case declines or the failed reflog close.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (upper-case old value written into the reflog): fixed.
- fix-proposal, MEDIUM (F5 clause claims a lock file for every git-dir write): fixed.
- fix-proposal, LOW (F4 dropped a close error, which can lose the reflog entry): fixed.
- fix-proposal, LOW (F1 `validSHA` redundant beside `lowerHex`): fixed.

No fork checked the changes made in response to these findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
