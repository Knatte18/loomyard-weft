# Card 5 — dobby-intake-triage-rules

**Create:**
- `plan:internal/dobbyengine#intakeConclusion` -> `type intakeConclusion struct`
- `plan:internal/dobbyengine#concludeIntakeAt` -> `func concludeIntakeAt(waiting, recorded []int, level AutonomyLevel, moduleRuns bool) intakeConclusion`
- `plan:internal/dobbyengine#triageAgentVerdict` -> `type triageAgentVerdict int`
- `plan:internal/dobbyengine#judgeTriageAgent` -> `func judgeTriageAgent(report TriageAgentReport, written, unreadable bool, now, deadline time.Time) triageAgentVerdict`
- `plan:internal/dobbyengine#TestIntakeTriageRules` -> `func TestIntakeTriageRules(t *testing.T)`

**Edit:**
- `internal/dobbyengine#daemon.concludeIntake`
- `internal/dobbyengine#daemon.concludeTriageAgent`

**Uses:**
- `internal/dobbyengine#readIntakeOutcomes`
- `internal/dobbyengine#intakeLine`
- `internal/dobbyengine/doc.go`

**Intent:**
Move the per-level conclusions of the intake step and the triage agent into pure functions (D1), in a new production file `internal/dobbyengine/intakerules.go`.

- `concludeIntakeAt` answers which issues still wait (the record's waiting issues less the recorded ones) and whether the line goes to the autonomy module or is posted to the orch, by level and whether the module runs.
  `daemon.concludeIntake` maps the `intakeagent.Record` to the waiting numbers before the call, so no row builds that record, then builds the line with `intakeLine` and hands it on or posts it.
- `judgeTriageAgent` is the verdict switch of `daemon.concludeTriageAgent`: settle, escalate, wait, restart, report unreadable, or no report by the deadline.
  The method maps a `readTriageAgentReport` error to `unreadable` and acts on the verdict.
  It calls `agentDeadline`, which calls `UsageLimitWaitWithin`, only once no written and readable report decides the verdict (`triageagent.go:174-209`);
  otherwise it passes a zero deadline, which the rule never consults.

The cadence rules of triage (`triageLineGoes`, `advanceTriage`) are already pure and get no new test (D1).
Behaviour does not change.

`TestIntakeTriageRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the level and module-runs cases of `TestIntakeStep_ConcludesAtEveryLevel` and the verdict cases of `TestTriageAgent`.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** two daemon methods call new pure functions; no signature changes, no caller outside `internal/dobbyengine`.
