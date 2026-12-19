---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The report states 110 overlapping pairs and a combined saving of 374, not 109 and 376: the census holds one more pair where only the first call repeats, and dropping a --parents call takes rank 8 from 284 to 283. The total reads about 6,300 because F1 also removes savings."
  - id: F7
    disposition: fixed-differently
    reason: "A nil-args row in an existing test passes with the fix removed, since cobra ignores -test.* flags. The unknown flag has to come from os.Args, which a parallel test cannot replace, so the case is one new non-parallel test covering Execute and ExecuteIn."
  - id: F8
    disposition: fixed
---

## Changes

All report changes are in `docs/research/git-call-census.md`.

- **F1:** rank 9 keeps the answer under the HEAD and upstream SHAs.
  The `ls-remote` rank keeps the batching half only, so it saves up to 136.
  The `headIdentity` proposal is dropped: each of its call sites serves a tree-change check.
  Twelve proposals remain, re-ranked, totalling about 6,300.
- **F2:** rank 2 covers `StageAndCommit` alone.
  `CommitEmpty` and `StageAllAndCommit` are named as left out, each with its reason.
  The note adds that a `pre-commit` hook would also run on a call with nothing staged.
- **F3:** a list after the unranked candidates covers `push`, `for-each-ref`, `merge-base --is-ancestor`, `update-ref`, `status` and `rev-parse HEAD^{tree} HEAD`.
- **F5:** row 1 and note 1 state the tracked-remote condition and a `pruneTags` condition.
- **F6:** a paragraph under the table states the overlap.
- **F8:** 1,209 is now 1,200.
  The figures that had counted the `--parents` calls follow: 675 to 674, 637 to 636, 284 to 283.
- **F7:** `TestExecute_NilArgsIgnoresProcessArgs` in `internal/clihelp/exec_test.go`.
  Red-checked with `inProcessArgs` returning `args` unchanged: both cases failed with `unknown flag: --no-such-flag`.
  The finding applies only while the run keeps the `clihelp` change.
  No ruling on that had reached this session, so a revert of the change must remove this test with it.

The change description `_lym/landing/summary.md` now says about 6,300, and `lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM (change description held the old totals): fixed.
- fix-code-consistency, LOW (row 1 and note 1 stated different conditions): fixed.
- fix-proposal, MEDIUM (the single fetch can delete local tags under `pruneTags`): fixed-differently, by stating the condition; the `--no-prune-tags` form was untested.
- fix-proposal, LOW (overlap is 110 pairs, not 109): fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
