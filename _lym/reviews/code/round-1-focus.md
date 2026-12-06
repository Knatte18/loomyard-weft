---
round: 1
focus:
  - "internal/dobbyengine/passes.go `drivePasses`: a cancelled run is dropped from `d.runs` unless a pass is in flight. Settle whether any reader of `d.runs` still needs a cancelled run, such as the leftover teardown or the kept-pair listing, and whether the state entry dropped for it loses anything a later `lym fabric remove` or a re-run reads."
  - "internal/dobbyengine/view.go `BuildView`: `view.Kept` is now filled from the full listing before the cancelled and done runs are removed. Settle whether a done run with a kept pair now appears in `Kept` where it did not before, and whether `slotRuns` still counts a cancelled run with its driver lock held or a pass in flight."
  - "internal/battencli/dobbyreads.go `HubSlots`: a cancelled run is skipped before the done-run driver-lock check. Settle whether this agrees with the `slotRuns` filter in `BuildView` and the scheduler's count in `starts.go`, so `beam.max_runs`, `beam.hub_max_runs` and the plan-ahead bound all free the place."
  - "internal/dobbyengine/starts.go `runGoing` and `countsAhead`: settle whether a cancelled run's slug can now start again while its pair is kept, and whether a pass still in flight for a cancelled run keeps counting."
  - "Tests in `starts_test.go`, `view_test.go` and `hubslots_integration_test.go`: settle whether the changed assertions still check what their names state, whether any was loosened, and whether the cancelled-run behavior is pinned once without duplicate coverage."
  - "The `Root-Cause:` trailer on the commit: settle whether it names the defect the diff removes. Check the new doc comments and the `doc.go` change against the code."
---

Seed focus for a diff of eight files in `dobbyengine` and `battencli`.
The decision record holds only the board entry under `## Goal`, which is the answer key: a cancelled run holds no run place, is not listed as running, and is owed no pass.
