---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go#skipsCheck
    summary: A finished run now stands at Finalize/done, so skipsCheck skips the pre-push owner check for every later commit or push of a finished run, where before the diff the run stood at Friction-Reflect/done and the check ran.
    fix: "In internal/loomcli/prepush.go, make skipsCheck's currentProducer seam return the run's state with its producer, for example `func() (string, shedengine.State, error)`, and have prePushCheckOf's closure return `status.CurrentProducer, status.State, err`. Then skip only when `producer == loomshed.NameFinalize && state != shedengine.StateDone`. Update the doc comment's Finalize sentence to say the skip covers a run whose Finalize has not finished. In internal/loomcli/prepush_test.go's skipsCheck table, feed the state through the fake seam and add a row DoneAtFinalize, with producer loomshed.NameFinalize, state shedengine.StateDone, want false and wantProducerRead true. The AtFinalize row keeps state running and want true. prepush_skip_integration_test.go's PairAtFinalize already writes state running and needs no change. Unverified: whether any other caller of skipsCheck exists beyond prePushCheckOf. grep showed only prepush.go:195 and the test."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/reportengine/timingspans.go:51
    summary: The goal asks to drop the row from reportengine's timing-span maps. The diff keeps the name "Friction-Reflect" in the arras/tapestry, darn and hardener maps under a new legacyFrictionReflectRow constant. No ruling or added entry licenses that departure.
    fix: Leave the code in place and defer this finding to the run's parent. The parent either keeps the legacy mapping, so the history of runs that already landed with a Friction-Reflect entry still counts under publish-finalize (timingspans.go:356 and :377 otherwise count them under other and raise a names-no-phase finding), or orders the strict drop from loomPhases, darnPhases and hardenerPhases, with the matching legacyFrictionReflectRow rows in timing_test.go.
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: contracts/recipes/arras-recipe.yaml:98
    summary: The goal makes the drop conditional on no hub holding a run whose status names Friction-Reflect, or Finalize with it next. No commit records that check. The change description reports it for the owner machine's hubs only, and says Finalize runs were still in flight there. A run left paused, blocked or failed at Friction-Reflect hard-errors on resume under the new recipes.
    fix: Leave the code in place and defer this finding to the run's parent. Before landing, the parent confirms that the in-flight Finalize runs the change description names have ended and that no hub on another machine holds a status naming Friction-Reflect, or accepts the risk. The way forward for a stranded run is the goto that internal/shedengine/run.go:243-250 already names.
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/timing_test.go:1014
    summary: The failure message hard-codes "Friction-Reflect row" while the rest of the test names the row through legacyFrictionReflectRow.
    fix: "In internal/reportengine/timing_test.go:1014, change the message to `\"run %s = %s ending %v; want finished, ending at its %s row %v\"` with arguments `slug, run.State, run.End, legacyFrictionReflectRow, end`."
---

The diff does what the goal asks for every point but one.
- `Finalize` is the sole terminal, with an empty `on_done`, in every loom recipe and in the pre-block fixture.
- The loomshed constant, constructor and interrupt policy are gone, as is the shedrecipe registry row.
- Every recipe, shape, progress and checklist test was updated, and none was loosened.
- No non-research file names the row outside reportengine's legacy constant, one test message and `tools/tokencount` historical data.
- Resume semantics hold. A done status short-circuits before the row lookup (`internal/shedengine/run.go:229`), and generic shedengine tests cover that and the empty-`OnDone` end (`TestStep_AlreadyDone`, `TestStep_DoneWithEmptyOnDone`).

The deleted `frictionreflect_test.go` files tested the stub and the Finalize-to-stub hand-off. Neither behaviour exists any more.

### [MEDIUM] Pre-push owner check is skipped for every finished run

**Location:** `internal/loomcli/prepush.go#skipsCheck`

**Issue:** `skipsCheck` returns true whenever the status names `Finalize`, whatever the state (`prepush.go:251-252`). Its stated reason, that Finalize judges origin and its owners itself, holds only while Finalize runs. Under the new recipes, a finished run's status is `Finalize`/`done` (`internal/shedengine/run.go:478-489`). Every later push of such a run now skips the owner and ended-entry check that the guard runs, including the PATTERN-owner-machine ownership stop. Before the diff, the same run stood at `Friction-Reflect`/`done` and the check ran.

### [MEDIUM] Timing-span maps keep the dropped row's name

**Location:** `internal/reportengine/timingspans.go:51`

**Issue:** The goal's third point asks to drop the row from reportengine's timing-span maps. The diff keeps the string under `legacyFrictionReflectRow` in all three maps. The change description names this as a departure, and its reason matches the code: without the mapping, a landed run's last stretch counts under `other` with a finding. But nothing in the record licenses it, so the call is the parent's.

### [MEDIUM] The goal's precondition check is partial and unrecorded

**Location:** `contracts/recipes/arras-recipe.yaml:98`

**Issue:** The goal's last line asks for a check that no hub holds a status naming `Friction-Reflect`, or `Finalize` with it next. Neither commit message mentions it. The change description says only the owner machine's hubs were checked, and that `Finalize` runs were in flight there, carried by the installed binary. Once the new binary is installed, a status left at `Friction-Reflect` in a non-done state refuses to resume (`internal/shedengine/run.go:243-250`).

### [NIT] Test message names the row literally

**Location:** `internal/reportengine/timing_test.go:1014`

**Issue:** The message spells the row name the constant already holds.

## Rejected

- The stale `TestFrictionReflect_*` names in `docs/benchmarks/test-redundancy.md`: that file is a measurement report, which the stale-figure rule exempts.
- The `docs/research/*` mentions of the row: they are recorded data, and none of those studies is acted on by this change.
- The deleted Finalize-pause and done-at-Finalize short-circuit tests: the shedengine step tests still cover the generic paths, and the stub-specific paths no longer exist.
