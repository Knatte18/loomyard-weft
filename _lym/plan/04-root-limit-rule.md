# Card 4 — root-limit-rule

**Create:**
- `internal/shuttleengine/limitrule.go`
- `internal/shuttleengine/limitrule_test.go`
- `plan:internal/shuttleengine#limitFacts` -> `type limitFacts struct`
- `plan:internal/shuttleengine#limitAsksSwitch` -> `func limitAsksSwitch(f limitFacts) bool`
- `plan:internal/shuttleengine#limitActionOf` -> `func limitActionOf(f limitFacts) limitAction`
- `plan:internal/shuttleengine#TestLimitRules` -> `func TestLimitRules(t *testing.T)`

**Edit:**
- `internal/shuttleengine#Run.switchAtLoadLimit`
- `internal/shuttleengine#Run.switchAccountAtLimit`

**Uses:**
- `internal/shuttleengine/doc.go`
- `internal/shuttleengine#limitAction`
- `internal/shuttleengine#Run.usageLimited`
- `internal/shuttleengine#TestCompletionSignal_NegativeVerdictReturnSites`

**Intent:**
Move the usage-limit choice (D2), the mapping of capability, limit reading, switch error and relaunch answer to a `limitAction`, out of `Run.switchAtLoadLimit` and `Run.switchAccountAtLimit` (`accountrelaunch.go`) into the new production file `internal/shuttleengine/limitrule.go`.

- `limitFacts` holds whether the engine is an `AccountSwitcher`, whether the caller needs an `ActivityReader` and whether the engine is one, whether a pause covers the run, whether the turn end reads as a usage limit, whether the switch failed, whether it answered relaunch, and whether the relaunch was declined.
  `Run.switchAtLoadLimit` sets the need for an `ActivityReader` and leaves the covered fact false, since it never reads `run.covered` today;
  `Run.switchAccountAtLimit` leaves the need false and fills the covered fact from `run.covered`.
- `limitAsksSwitch` reports whether the switch is asked: the engine is a switcher, it is a reader when the caller needs one, no pause covers the run and the turn end is limited.
- `limitActionOf` maps the answer: a failed switch or a declined relaunch is `limitUnhandled`, a relaunch is `limitSwitched`, any other answer is `limitWaits`.
- Each caller fills the facts in the order it reads them today, so an engine is asked no reading the old code did not ask:
  the limit reading only once the engine can switch and no pause covers the run, the relaunch answer only after the switch.
  It keeps every engine call, log line, API-error bookkeeping, relaunch and return at its site, choosing from the value.
- `Run.usageLimited` folds only, and `accountrelaunch.go`'s counted returns stay where they are (D3).

`internal/shuttleengine/limitrule_test.go` holds `TestLimitRules`, a `tier0` table test whose rows build `limitFacts` for each arm:
no switcher, a switcher with no activity reader where the caller needs one, the same engine where the caller needs none, a covered run, no limit, a failed switch, a relaunch, a relaunch declined, and a switch that moved nothing.
It runs in under 0.1 seconds of one `tier0` run.

**ImpactSummary:** Two unexported `Run` methods in `accountrelaunch.go` delegate their decision to new pure functions; signatures unchanged, so their callers in `wait.go`, `loadturn.go` and `apierrorretry.go` are untouched.
