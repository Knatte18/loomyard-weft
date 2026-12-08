---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "syncPacks now reports a failed index build, and also reindexes before every build, since a read run over a failed build (F9) leaves a partial index that the proposed edit would trust; a failed rebuild before the retry reports its error instead of the read's not-found."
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
  - id: F9
    disposition: fixed-differently
    reason: "A read over a failed sync is returned only when it also looked up no object; returning every successful read, as proposed, lets TagRefs skip tags it failed to look up and succeed with a short list."
  - id: F10
    disposition: fixed
---

## Changes

- F1, F9 (`9f29c61e1`, `6d53da2f1`): `internal/gitrepo/gogit.go`, `doc.go` and `PATTERN-gitrepo-client-boundary`.
  - `syncPacks` drops a failed build and returns its error.
  - Over a failed sync, `readGoGit` returns only a read that succeeded without looking up an object.
    `checkoutStorage` records the lookups.
  - New step "a broken pack index fails object reads and is not kept" in `TestGoGit_StandaloneRepo`.
    Red-checked: without the lookup condition it failed with `TagRefs() over a broken index = ([], nil)`.
- F3, F5, F6, F7, F10 (`9d07ee69f`): `gogit_test.go`, `parity_test.go` and the PATTERN's list of regression tests.
  - F3: new step "a read is retried when its object was packed while it ran".
    Red-checked: with the retry removed it failed with `object not found` and `reindexCount = 0; want 1`.
  - F7: the absent-sha step wants no reindex.
    Red-checked: with the unchanged-pack-set early return disabled it failed with `reindexCount = 5`.
  - F5, F6, F10: comments and failure messages reworded.
- F4, F8: `_lym/landing/summary.md`, validated with `lym loom validate-description`.
  No CPU figure was measured.

`lym gate test --tier 1 ./internal/gitrepo` passed on the final code, before a comment-only rewording of `readGoGit`'s doc.

## Self-check

- fix-code-correctness, BLOCKING (a read over a failed index build succeeds with skipped objects): fixed.
- fix-proposal, MEDIUM (the same defect): fixed with the finding above.
- fix-affected-set, MEDIUM (the same defect): fixed with the finding above.
  Its proposed change to the tag closure was not made, since the lookup condition covers every closure.
- fix-consistency, LOW (`doc.go` lacked the failed-build behaviour): fixed.
- fix-consistency, LOW (`readGoGit`'s doc contradicted itself on errors passing through): fixed.

## Disputed

## Deferred

## Rulings
