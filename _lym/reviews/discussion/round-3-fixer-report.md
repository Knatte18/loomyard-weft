---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- F1, D6 "How the dobby treats a parked run" and "How it resumes":
  - A parked run takes no slot only while Pending lists a dependency.
  - The record defines the resuming interval, from the resume pass's spawn to the committed clear of the park mark, and cites the dobby's empty aside in `internal/battencli/dobbyreads.go`. In that interval, a run whose pass is in flight or whose driver lock is held takes a slot and gets no second resume.
  - The dobby ends processes, the session and the window only while Pending lists a dependency.
  - Each resume takes a slot before the dobby weighs the next, so it resumes only as many runs as there are free slots.
  - Batten passes `--resume-parked` to Run-Shed, which spawns `lym loom start` whatever the respawn count says, and resets the count. The `respawnCap` reasoning is given.
  - Constraints gains the Run-Shed respawn fact.
  - New criteria cover the tick between the resume and the clear (Tier0), resumes limited to the free slots (Tier0), and the spawn after several parks (Tier0, battenshed). The Tier2 crash criterion now applies only while a dependency is pending.
- F2, D5 step 4:
  - A recorded scope of off or deferred skips the re-capture.
  - Every branch-point reader, `pairMergeBase` and `gitFacts`, takes the merge record's merged tip when a merge record exists. The record also states why the merge record survives a goto back, and that the import from `internal/driftcli` to `landingshed` is admitted.
    - The review's unverified import fact was checked: `internal/driftcli` has no seam test, and landingshed's allowlist holds no drift package.
  - A refused or failed capture halts under `CaptureHaltPrefix`. `CheckMainCapture` admits `lym drift capture` at that halt and `deferAdmitted` admits `lym drift defer`.
  - The `checkmain.go` Fact now names both readers, and a `deferAdmitted` Fact was added.
  - New criteria in D3 and D5: the capture passes through the detached child as well as in process, the skip holds on scope off or deferred, and both verbs are admitted at the halt.
- F3, D6:
  - A new bullet adds the goto admission. The recipe owner tells it, as it tells its Guard. It applies under the run lock to a running run with a committed park mark, and the move leaves the run paused.
  - The clear-paths entry now clears the mark in `GotoAdmitted`, once the move is written, so a refused goto leaves the run parked.
  - The criterion now expects the run judged Paused, not Running, and a criterion was added for a refused goto that leaves the run Parked.
  - Constraints gains the `shedengine.Goto` fact.
  - The refusal list gains a failed clear after the move.

## Self-check

The self-check changes are also in the decision record:

- D5 step 3 commits the park-mark clear on its own, before the merge.
- The goto admission also requires a free driver lock and a free batten run lock.
- The goto hook keys on the mark the record holds, never on the row the goto leaves. It marks the record merged and settled on a goto to Plan-Write when the record holds a merged tip and is not settled.
- A failed clear fails the goto, unlike the hook's retire step.
- The dobby caps its resumes of a parked run at `respawnCap`, then posts a dead-driver notice. The notice's way forward is a goto to the run's own row, then `lym loom resume`.
- The Tier0 slot criterion is limited to a run with a dependency pending.
- The checkmain Fact's wording was corrected, and the `deferAdmitted` Fact gained the case it was missing.
- Criteria and refusal-list entries were added to match.

Self-check findings by lens:

- fix-consistency, MEDIUM, the goto admission moves a run whose resume driver is live: fixed (the admission requires a free driver lock and a free batten run lock).
- fix-consistency, MEDIUM, the Tier0 criterion says no parked run takes a slot: fixed (limited to a run with a dependency pending).
- fix-consistency, LOW, the hook's existing retire step never fails a goto: fixed (the record states that the clear departs from the retire step, and why).
- fix-claims, MEDIUM, "two callers" of `CheckMainCapture` is wrong: fixed (now reads "two readers", and names the Drift-Baseline `BranchPoint` seam that `pairMergeBase` feeds, checked at `internal/loomcli/driftwiring.go:186`).
- fix-claims, MEDIUM, retrying a goto after a failed clear does not clear the mark: fixed (the hook keys on the mark, not on the row left). This duplicates fix-way-forward's first finding.
- fix-claims, LOW, the `deferAdmitted` Fact omits the baseline-fault case: fixed.
- fix-proposal, MEDIUM, the goto admits a run with a live driver: fixed. This duplicates fix-consistency's first finding.
- fix-proposal, MEDIUM, resetting the respawn count removes the bound on a resume that keeps dying: fixed (the dobby caps its resumes and posts a notice that names a way forward).
- fix-proposal, MEDIUM, a step 3 Stuck before the clear is committed loops: fixed (the clear is committed on its own before the merge). This duplicates fix-way-forward's second finding.
- fix-way-forward, MEDIUM, the retried goto does not clear: fixed (see fix-claims).
- fix-way-forward, MEDIUM, a resume that ends Stuck is resumed forever: fixed (see fix-proposal).

Every fork returned a report.

## Disputed

None.

## Deferred

None.

Two items the review placed below the incremental bar were left as they are, since no finding asks for them. Both are for the writer and the parent:

- The arbiter's added entry orders the second Open risks bullet deleted and Q11 in the support log corrected.
- Below-bar items on D2's yield and D5 step 8.

## Rulings

None.
