---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed list holds a range only when Baseline and the head differ, so after a turn that committed nothing the next parent merge would not move Baseline and the parent's commits would count as the fixer's. The record also keeps merge_from, the head left for the merge, and rebaseAfterParentMerge moves Baseline on that instead of on the last carried range's end."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## What changed

Commits: `0aaec5997` (F1, F2, F3, F4, F9, F11), `79a5fa285` (F10) and `159bb3e76` (self-check).

- **F1, F2.** A turn that ends on a moved parent is no longer judged.
  `carryFixerChange` keeps its range in the new `carried` field and `judgeFixerChange` adds it to the change made since the merge.
  The fix review is told the carried ranges through `cap_reason`, and its stencil says to read them.
  Judging moved from `finalize.go` to the new `finalize_judge.go`, since the file passed its line ratchet; the entry is lowered to 1421.
- **F3.** A run with no queue entry gets one with outcome `failed` before it waits.
  On the point the review left unverified: the only removal I found is the one at Done, and `Prune` keeps an entry with an outcome.
  A cancelled run therefore leaves its entry; see Deferred.
- **F4.** A wait that a covering pause ended no longer counts as the run's one wait.
- **F6, F7, F8.** `_lym/landing/summary.md` edited as proposed, plus two lines on the new record fields; `lym loom validate-description` passes.
  It is not committed by this round.
- **F9, F10, F11.** Comment and doc text updated.

Red-checked in one `lym gate test --tier 0 ./internal/landingshed` call with each fix broken, where all four new rows failed:

- `a change over the caps that left the gate failing is reviewed only once the merged parent passes` (F2): the fix review ran after verify 2, not 3.
- `two turns under the caps on either side of a merge are reviewed together` (F1): no fix review ran.
- `a pull-request landing with no entry yet` (F3): the entry had no outcome.
- `again after a pause that covered it ended its wait` (F4): no sleep before the landing.

The last `lym gate test --guards` call passed.

## Self-check

All three lenses returned a report.

- fix-code-consistency 1, MEDIUM, `PATTERN-landing.md` not updated for F3 and F4: fixed.
- fix-code-consistency 2, LOW, stale docstrings in `fixreview.go`: fixed.
- fix-code-consistency 3, LOW, halt and acceptance texts naming the wrong range: fixed.
- fix-code-consistency 4, LOW, the stencil pointing at the wrong line: fixed.
- fix-code-consistency 5, LOW, a lost referent in the `landingwait` package doc: fixed.
- fix-proposal 1, LOW, a cancelled pull-request run leaves its queue entry: deferred, see below.
- fix-proposal 2, LOW, a halt naming an empty range: fixed, with fix-code-consistency 3.
- fix-code-correctness 1, LOW, halt reasons naming the wrong range: fixed, with fix-code-consistency 3.
- fix-code-correctness 2, LOW, the acceptance section omitting carried commits: fixed, with fix-code-consistency 3.

## Disputed

None.

## Deferred

- fix-proposal 1: a later run of the same slug inherits the cancelled run's `failed` outcome and lands alone.
  A cancelled run that went through the fixer already left such an entry; F3 extends this to pull-request landings.
  Closing it needs the run cancel or removal path to remove the queue entry, which is outside this round's findings.

## Handed to the parent

None.

## Rulings

None.
