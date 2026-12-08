---
round: 1
focus:
  - "internal/landingshed/finalize.go: recordLanding runs at line 749 and pushRecords later; settle whether the copy keepDescription writes into KeptDir is staged by the run's status commit on every path, including a resumed Finalize, or whether some ordering leaves description.md untracked and lost at Worktree-Teardown."
  - "Settle whether every way a run can land empty reaches keepDescription: a landing through a pull request (review or trail), a resumed or record-adopted landing, and any other caller of Deps.RecordLanding; an empty landing that bypasses recordLanding's call site keeps nothing yet still gets the notice."
  - "internal/battencli/dobbyreads.go: KeptDescription is set from shedrun.KeptDescriptionRel whenever the landed-commit record marks the landing empty, not from whether the copy exists; settle whether the notice can name a file that was never written (KeptDir empty, failed copy, missing DescriptionPath), and whether the worktree-relative path tells the orch where to find it once the worktree is torn down."
  - "internal/dobbyengine/landnotice.go rememberRuns: the new `run.Landed && run.EmptyLanding` case sits ahead of the read checks; settle that it keeps the documented rule that a run first seen past its Land row gets no line, that the line is owed once and not re-owed each tick after a successful post, and that the hand-back class really bypasses the batched-landing path at its send site."
  - "internal/shedrun/kept.go KeepDescription: settle whether reusing usageLockSuffix for the tracked-file lock is correct, and whether replacing an earlier kept description on a re-run is the right behaviour."
  - "Scope against the Goal: the board entry asks that an empty diff halts for the parent or at least mails it, and that a bench or study run's report lands as a file; settle whether the diff's mail-plus-keep answer covers the entry, and whether the change description's choice to leave study runs' report handling untouched is a gap the entry licenses."
  - "Change description: check its claims against the diff, including that both new TestLandNotices rows and the Finalize assertion fail on the merge base, and the Merge danger call: two-way with blast radius `dobby`, while the diff also changes Finalize in landingshed and adds a file to the run's tracked records."
  - "Test economy: settle whether the two new TestLandNotices rows each pin a distinct behaviour or one row could hold both, and whether the Finalize test's new assertions cover the failure paths keepDescription logs."
---

The diff is small; the risk sits in ordering and path coverage around Finalize's landing and in what the notice claims about a file it never checks.
