---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`aadcdf551`): three rows in `TestInvalidRevisionsAreRefusedBeforeGitRuns`.
  The fact the review left unverified holds: with the checks broken, each new row failed inside the go-git open with "repository does not exist",
  and the run counted no process.
  Red-checked at tier0 by letting `DeleteRemoteTagsLeased` skip its `validSHA` check and `DeleteRemoteBranchLeased` accept an empty lease;
  the three new rows failed with that error in place of `ErrInvalidSHA`.
- **F3, F4, F5, F8** (`1bf8cc4b8`): the lock cleanups in `pushRounds` and `startUnderHeldLock`, `awaitLanded` as a method that fails on an early result,
  and the doc comments moved from the three flows to their steps.
  F5 was red-checked at tier1 by making `PushBranch` of `ahead` return `ErrPushRejected` at once:
  `TestRemoteRefsLock` failed after 0.91 s, naming `PushBranch()` and its error.
  The F3 and F4 cleanups add no assertion and were not red-checked.
- **F6**: the git-call figure is 1,373, from `lym gate test ./internal/gitrepo --no-carry --tier 1` after these changes (134 of 134 passed).
  It differs from the review's 1,377 because the fix changed tier1 tests and was measured again, as the finding asks;
  only comments changed in those files after the run.
- **F7**: the closing sentence and the four missing items in `_lym/landing/summary.md`.

`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description did not name the refusals F1 added: fixed, with one sentence in `_lym/landing/summary.md`.
  The lens left the F7 set unchecked.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
