---
round: 2
focus:
  - "In `internal/pauserecord` (`CoveredError` in record.go, `heldLine` in hold.go) and `internal/tenderengine` (resume.go, bolthold.go): for each combination of an entry's `HoldReason` and `Caller`, including a hold set over an adopt's bolt-hold entry, does the way forward each message names succeed in that state, and does a test reach the message and assert it?"
  - "In `internal/dobbyengine/pauselift.go` and the pause fields `internal/battencli/dobbyreads.go` reads: can the pause lift resume a run the orch held, including a hold set and lifted by `lym tender resume <slug>` between two dobby ticks or while the dobby is down?"
  - "In `internal/dobbyengine/pauselift.go` (`nextPauseEpisode`, `stoppedWhileCovered`, `liftResumable`): which stops does the lift resume, compared with the decision record's limit to the hand-back for that pause? Check stop times against the one-second precision of history entries, and stops that leave no history entry."
  - "In `internal/tenderengine/bolthold.go` (`SyncBoltHold`, `keepAsHold`): after a machine move, a failed step or an entry that changed underneath, are the hold reason, the sessions and the reported slugs what the function's doc comment says?"
  - "Tests of the new behaviour: do `DobbyRuns` (PausedSince, PauseHold, StoppedAt), the lift resume of a run whose driver has not parked, each refusal of `liftResumable`, the drop of a done run's episode and `lym tender pause <slug> --hold <reason>` each have a test that would fail if the behaviour broke?"
  - "Do `contracts/orchrole/orch-role.md`, the tender resume and pause help, `docs/overview.md`, the doc comments on bolt-hold entries and `_lym/landing/summary.md` (its `## Merge danger` blast radius included) match what the code does for a pause lift and a hold reason?"
---

The entries cover the areas where round 1 raised findings.
