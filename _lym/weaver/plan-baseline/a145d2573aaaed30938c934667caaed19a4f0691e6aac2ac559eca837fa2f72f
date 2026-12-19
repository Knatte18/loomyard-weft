# Card 4 — dobby-cadence-rules

**Create:**
- `internal/dobbyengine#apiErrorDue`
- `internal/dobbyengine#waitCheckDue`
- `internal/dobbyengine#waitRemindersDue`
- `internal/dobbyengine#knockOffRemindersDue`
- `internal/dobbyengine#reportDue`
- `internal/dobbyengine#advanceReportMark`
- `internal/dobbyengine#batchedClass`
- `internal/dobbyengine#keptPairsNotice`
- `internal/dobbyengine#TestCadenceRules`

**Edit:**
- `internal/dobbyengine#daemon.apiErrorNoticeDue`
- `internal/dobbyengine#daemon.waitReminders`
- `internal/dobbyengine#daemon.remindOfWaits`
- `internal/dobbyengine#daemon.remindOfKnockOffs`
- `internal/dobbyengine#daemon.reportFlush`
- `internal/dobbyengine#daemon.deliversBatched`
- `internal/dobbyengine#daemon.noticeKeptPairs`

**Uses:**
- `internal/dobbyengine#keepEpisode`
- `internal/dobbyengine#keptPair`
- `internal/dobbyengine/doc.go`

**Intent:**
Move the once-per-episode and cadence rules of run notices, wait reminders and report flushes, and the kept-pair choice, into pure functions (D1), in a new production file `internal/dobbyengine/cadencerules.go`.

- `apiErrorDue` is the decision of `daemon.apiErrorNoticeDue`: the same key already revived is noticed; a status written since the last revive resets the count; otherwise one revive is counted and the notice goes from the `apiErrorReviveStreak`-th revive on.
  The method calls it, sends the revive through `ReviveAPIError` when `revive` is set and stores `next`.
- `waitCheckDue` is the once-per-`waitCheckInterval` gate of `daemon.waitReminders`.
- `waitRemindersDue` and `knockOffRemindersDue` return the slugs and post keys due a reminder:
  a wait shorter than the interval is not due, and one reminded less than the interval ago is not due again.
  The away-presence reset and the pruning of reminders whose post is gone stay in the methods, which act on the lists.
- `reportDue` is the `ReportBatchMin` cadence of `daemon.reportFlush`, and `advanceReportMark` its mark advance (drop the reported ids no longer held, add the listed ones, set `Flushed`).
- `batchedClass` is the list rule of `daemon.deliversBatched`: a batchable class is named in the `OrchWakeBatched` list.
  The method keeps the `LoadConfig` read and checks `hubevents.BatchableClasses` ahead of it, as today (`reportflush.go:54-65`), so an unbatchable class loads no config.
- `keptPairsNotice` builds the kept-pair line of `daemon.noticeKeptPairs` from the runs `keptPair` keeps, or "" for none.
  The method keeps the owed flag and the post.

Behaviour does not change.
Each method reads each fact only at the point it reads it today and only when every earlier check passed;
an unread fact holds a value the rule never consults, and a read error stays in the method at today's point.

`TestCadenceRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the cases of `TestRunNotice_APIErrorRevive`, `TestWaitReminders`, `TestWaitReminders_CheckAtMostOnceAMinute`, `TestReportFlush_TheDefaultKeysBatchIntoOneMailPerInterval`, `TestReportFlush_LandingDelivery` and `TestKeptPairs`.
The once-per-episode rule is `keepEpisode` and `noticeKey`, and the notice conditions are `judgeAgents`: all three are already pure, so they get no new function and no new test (D1).
Card 8's pass flow holds the once-per-episode wiring as a step, and `TestRunNotice_OncePerEpisode` and `TestRunNotice_Conditions` stay for the package's cut card to judge.
No row asserts a notice's wording beyond the slugs a kept-pair line names (D6).
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** seven daemon methods call new pure functions; no signature changes, all callers inside `internal/dobbyengine`.
