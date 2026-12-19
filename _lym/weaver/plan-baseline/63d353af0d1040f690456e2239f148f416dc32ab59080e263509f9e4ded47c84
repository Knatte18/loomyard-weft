# Card 17 — orch-trigger-table

**Create:**
- `plan:internal/orchengine#TestWatcher_Triggers` -> `func TestWatcher_Triggers(t *testing.T)`

**Delete:**
- `internal/orchengine#TestWatcher_BelowThresholdNoInjection`
- `internal/orchengine#TestWatcher_UnknownUsageNeverTriggers`
- `internal/orchengine#TestWatcher_ManualRequestBelowThresholdCyclesWithoutGrace`
- `internal/orchengine#TestWatcher_SoftTriggerFiresOnStopAndWaitingAfterSoftIdle`
- `internal/orchengine#TestWatcher_HardTriggerFiresOnWaitingAfterIdleGrace`
- `internal/orchengine#TestWatcher_HardTriggerKeepsIdleGraceWhenLongerThanSoftIdle`
- `internal/orchengine#TestWatcher_SoftThresholdAtOrAboveHardNeverFires`
- `internal/orchengine#TestWatcher_RequestedTriggerRecorded`
- `internal/orchengine#TestWatcher_StaleReadingIsRereadBeforeFiring`
- `internal/orchengine#TestWatcher_HardTriggerRereadBelowCapDoesNotFire`
- `internal/orchengine#TestWatcher_RequestedCycleFiresOnSmallReadingWithoutReread`

**Uses:**
- `internal/orchengine#newWatchEnv`
- `plan:internal/orchengine#watchEnv.withSoftTrigger`
- `internal/orchengine#Watcher.Tick`

**After:**
- `16-orch-rig`

**Intent:**
Fold the watcher's one-case trigger tests into one `tier0` table over the rig (D4, D5), the trigger rule reached through `Watcher.Tick` over the `watchEnv` fakes (D2).

`TestWatcher_Triggers` goes in `internal/orchengine/watcher_test.go`.
A row sets the reading (below, at and above the soft and hard thresholds, unknown, stale), the session's idle time and event (stop, waiting), and any cycle request, then ticks and asserts the trigger the state records (`TriggerSoft`, `TriggerHard`, `TriggerRequested` or none), whether a reread was asked, and whether a handoff was injected.
Its rows are the cases of the eleven deleted tests, each with its assertion: below threshold no injection, unknown usage never triggers, a manual request below threshold cycling without grace, soft on stop and on waiting after soft idle, hard on waiting after idle grace, hard keeping a longer idle grace, a soft threshold at or above the hard one never firing, a requested trigger recorded, a stale reading reread before firing, a hard reread below the cap not firing, and a requested cycle firing on a small reading without a reread.
`TestWatcher_AboveThresholdInjectsHandoffPersistedFirst` asserts the handoff's persist order too, so it goes to card 18's cycle flow rather than here.
The table runs in about 0.2 seconds of one `tier0` run, on the rig's fake clock.

**ImpactSummary:** Test-only inside `internal/orchengine`: eleven tests fold into one table in `watcher_test.go`; no helper, production file or other package changes.
