```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I traced each function and branch the diff adds or changes with concrete inputs, checking for wrong results, misreported errors and inconsistent state.

**Per function or branch: the case I ran, and the result**

- **Recipe `Finalize` with `on_done: ""`**, in arras, darn, hardener, sampler and the tapestry fixture. Case: Finalize returns Done. The Done branch takes the empty-`OnDone` path (`internal/shedengine/run.go:478-489`) and saves the status as `Finalize`/`done`. `checkFinalizeEndsInTerminals` walks `onDonePath(Finalize)`, gets `[Finalize]`, and `[1:]` is empty, so it passes (`internal/shedbuild/loomcontract.go:174-190`). The terminal `Finalize` is in `terminals`. Correct.
- **Tapestry `Arras` block with an empty `on_done`.** Case: the inline arras run ends at its last row. Finalize's empty `on_done` ends the run and the block's own `on_done` is also empty. Correct.
- **Resume, status `Friction-Reflect`/`running` or `paused`** (an old run). The lookup finds no row. The step fails with an error that changes nothing on disk and names the goto way forward (`run.go:243-250`). Not silent. This is the case the goal's precondition rules out. Correct.
- **Resume, status `Friction-Reflect`/`done`.** The done short-circuit returns before the lookup (`run.go:229-231`). Correct.
- **Resume, status `Finalize`/`running`** (old binary, mid-call). Finalize is called again (its interrupt policy is still Reinvoke). Its Done now ends the run at Finalize. Correct.
- **Pause requested during Finalize under the new recipe.** Finalize's Done saves `done` straight away and no later step reads the pause. The run ends rather than pausing at a dead row. Correct.
- **Timing phase tables (`loomPhases`, `darnPhases`, `hardenerPhases`).**
  - Old history ending in `Friction-Reflect`: `legacyFrictionReflectRow` gives publish-finalize, so no "names no phase" finding.
  - New history ending at `Finalize`: publish-finalize.
  - In-flight run whose current producer is `Friction-Reflect`: `RowPhase` gives publish-finalize (`timingspans.go:370-380`).
  - All correct.
- **`InterruptPolicies`, the registry and `entries_simple`.** I removed the entries in my head and found no dangling key or constructor among the rows that remain. Correct.
- **Changed test expectations.**
  - `progress_test`: the Finalize tuple is now `""` and `ProgressAt(Finalize)` is the last step.
  - `darnrecipe_test`: Finalize's routing is all empty.
  - `blockrecipes_test`: the last row is Finalize with an empty `OnDone`.
  - `shape_test`: the terminal is Finalize.
  - `recipe_test`: the entry numbers drop 25 and 13.
  - `wiring_commitstatus_test`: `Finalize`/`done`.
  - Each still checks what its name says. Correct.
- **Readers of `CurrentProducer == Finalize` that never saw a finished run at Finalize before.** A finished run used to stand at `Friction-Reflect`; it now stands at `Finalize`/`done`.
  - `battenshed.FinalizePastMerge`: the switch's default returns false for `done`, the same as before. Correct.
  - `fabriccore.FinalizeEnteredByPair`: the history holds Finalize, so `entered` comes back true. Correct.
  - `loomcli/wiring.go:333`: the `done` case comes first. Correct.
  - `looplock.go:202` and `battencli/parentlock.go:72`: both require `running`. Correct.
  - `loomcli/prepush.go:252` `skipsCheck`: changed behaviour, see the finding below.

**Findings**

1. **Severity LOW, class `design`.** Location: `internal/loomcli/prepush.go:252`.
   - Summary: a finished run now stands at `Finalize`/`done`, so `skipsCheck` returns true and every push or commit of a finished run skips the pre-push owner check. Before the diff, a finished run stood at `Friction-Reflect`, so the check ran.
   - The skip's stated reason is that Finalize judges origin and its owners itself (`prepush.go:233`). That holds only while Finalize is running, not once the run is `done`.
   - Evidence: `prepush.go:231-252` keys the skip on the producer name alone. The new terminal comes from `run.go:478-489`, which saves `def.Name` with `StateDone`.
   - Fix: skip only when the producer is Finalize and the state is not `done`, or confirm that a push after `done` needs no owner check.

Tool calls:
1. `sed timingspans.go:300-400`: the phase-assignment and in-flight current-producer path, which the manifest's span (lines 1-140) did not cover.
2. `grep NameFinalize/"Finalize"` in non-test Go: every reader of the Finalize row name, which a finished run now stands at, was beyond the manifest.
3. `sed` of `prepush.go`, `arm.go`, `wiring.go`, `start.go`, `battenshed/innerrun_owner.go`, `fabriccore/endedrun.go`, `pawlengine/beamawait.go` and `runfsm` `TransitionState`: to see whether each reader also checks the state.
4. `sed innerrun_owner.go:140-215` and `prepush.go` (header and callers): the default branch of `FinalizePastMerge` and the skip's purpose.

I created no throwaway repositories.
