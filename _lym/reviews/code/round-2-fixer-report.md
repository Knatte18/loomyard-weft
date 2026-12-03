---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The split and the tier 0 table are built as proposed. The proposed removal of the whole deferral bullet from _lym/landing/summary.md was not made: the bullet also deferred the batch's take and bisect rules, which this fix does not move (takeBatch, stands and bisectBatch still mix reads with decisions, with no tier 0 table), so it is narrowed to those two."
---

## Changes

Commit `49ae71546`:

- `internal/landingshed/finalize_batch.go`: `memberFacts` holds what has been read about a queued run, and the pure `memberMayLand` decides from it.
  `judgeMember` reads the seams in the old order and stops at the first fact that leaves the run out or the first failed read,
  so no later seam is called for such a run.
  The pull-request reads moved into `memberPullRequest`.
  `resolveWithParentRule` was read for the fact F1 left unverified: it does I/O, reading GitHub's rules for the parent branch, so its decision goes into the facts.
- `internal/landingshed/finalize_batch_test.go`: `TestMemberMayLand_LeavesOutEveryCause`, a tier 0 table with a row per cause `memberMayLand` decides and a `NoCause` row that lands.
- `TestFinalizeQueue_LeavesOutAMember` is unchanged and stays as the flow test.

Commit `9f54e939d`, the gate finding: the first line of `memberPullRequest`'s comment reached the line limit, so it is split into two sentences.

`_lym/landing/summary.md`, validated with `lym loom validate-description`:

- a What changes bullet for the split, replacing "No production code changes.";
- the deferral bullet narrowed to take and bisect, and a Design decisions bullet on stopping at the first cause;
- the blast radius changed from `loomcli` to `landingshed`, since the validator takes one word and the production change is there.

Gate:

- `lym gate test ./internal/landingshed ./internal/loomcli`: tier 0, 2935 passed, 0 failed, 117 skipped.
- `lym gate test --tier 1 ./internal/loomcli -- -run 'TestFinalizeQueue' -count=1`: 70 passed.
- After the comment split in `9f54e939d`, `lym gate test ./internal/landingshed`: tier 0, 1019 passed, 0 failed, 5 skipped.

Red-check of `TestMemberMayLand_LeavesOutEveryCause`, each break restored and `git diff` empty afterwards:

- with `memberMayLand` always answering true, every leave-out row failed with `want false`;
- with it always answering false, `NoCause` failed with `want true`.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, removed deferral bullet also covered take and bisect: fixed with own change, a narrowed bullet (counted in F1's disposition).
- fix-affected-set, MEDIUM, same removed bullet: merged with the finding above, fixed the same way.
- fix-consistency, MEDIUM, new design bullet claimed a member's reconcile acts on the run, though it only judges: fixed, the bullet now gives the true reason.
- fix-proposal, LOW, "a row for each cause" claimed more than `memberMayLand` decides: fixed, now "each cause it decides".
- fix-consistency, LOW, same sentence: merged with the finding above.
- fix-affected-set, same sentence, raised within its MEDIUM: merged with the finding above.

The commit subject of `49ae71546` ends "with a row for each cause"; it means the causes `memberMayLand` decides.

## Disputed

## Deferred

## Rulings

None reached this round.
