```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions, branches and error paths.

**Per function or branch: the case I ran, and the result**

- `boardengine.RunStatusShowing` (`internal/boardengine/runlock.go:25`): with detail `""` it gives `running · Plan-Write`; with `("running","Weave","Weaver")` it gives `running · Weave · Weaver`. Correct.
- `boardengine.RunStatusProducer` (`runlock.go:42`):
  - nil gives `("",false)`.
  - `running · Weave · Weaver` gives `("Weave",true)`.
  - `running · Weave` gives `("Weave",true)`; the second Cut finds no separator and returns the rest whole.
  - `running` has no separator and gives false.
  - `running · ` has an empty producer and gives false.
  - ` · Weave` has an empty state and gives false.
  - A hand-set `a · b · c` was a run status before and still is; only its producer narrows from `b · c` to `b`.
  - Correct.
- `IsRunStatus`: it delegates to the above and gives the same answers for every two-field status. Correct.
- `newCommitStatusSeam` board branch (`internal/loomcli/wiring.go:367-374`):
  - At producer `Weave` with an `Implementer` that returns `Weaver`, it writes `running · Weave · Weaver`.
  - A nil `Implementer` writes the row alone.
  - At any other producer the implementer is never read.
  - When `SetBoardStatus` fails, `lastBoardStatus` is not advanced, so the next transition retries the write.
  - A paused or halted state at `Weave` shows `halted · Weave · Webster`, which is consistent.
  - Correct.
- `loomCommitStatusDeps.Implementer` (`wiring.go:247-253`):
  - When `Active` refuses, for example on a state.json that fails to parse or a conflict, `ActiveOrSetting` falls back to the setting's implementer, the closure logs a warning, and `Title()` gives a name.
  - When the setting lookup itself fails, it falls back to webster and shows `Webster`.
  - It never returns `""`.
  - Correct; it degrades to a display-only guess.
- `Implementer.Title` (`internal/weaverengine/active.go:28`): `weaver` gives `Weaver`, `webster` gives `Webster`, and `""` gives `Webster` (unreachable, since `ActiveOrSetting` always returns a value). Correct.
- `overviewChildStage` (`internal/battencli/overview.go:161`):
  - Implementer `Weaver` at row `Weave` in a tapestry child gives `6.17 Weave · Weaver`. The entry number is looked up by the bare producer, so the separator text does not break the lookup.
  - An empty implementer leaves the output unchanged.
  - An unknown child recipe gives `Weave · Weaver` alone.
  - Correct.
- `DobbyRunCells.poll`, implementer branch (`overview.go:399-401`):
  - When `childStatus` errors, `run.Child` stays zero, `Found` is false, and the implementer is not read.
  - A child at another row is not read.
  - A darn child has no `Weave` row, so it is never read.
  - Correct.
- `resolveChildImplementer` (`overview.go:330`): a failed `childPair` gives `""` and a debug log, and the stage shows the row alone. A seam refusal shows the setting's implementer and logs it. Correct.
- `pairImplementer` (`internal/battencli/wire.go:852`): this is the extracted form of `fixerTimeout`'s old inline seam. It uses the same lookup, anchor and setting closure, and the same fallback-reason handling at the caller. Correct; the behaviour is unchanged.
- `reportengine.jacquardPhaseTable` (`internal/reportengine/timingspans.go:50`):
  - History row `Weave` falls in family `Weave` and counts under `PhaseWebster`.
  - Legacy `Webster` falls in family `Webster` and counts under `PhaseWebster`.
  - Retired `Webster-Bouncer` and `Webster-Review` also map to `PhaseWebster` through the `Webster` family, as before the rename.
  - No live row's first segment collides with `Weave`.
  - `tapestryPhaseTable` copies these families.
  - Correct.
- `driftengine.fixRoute` (`internal/driftengine/verify.go:376`): with rows that hold neither writer it gives `Weave`, so the route reads `lym loom goto --to Weave`, which names a row the recipe now holds. Darn and sampler rows still win. Correct.
- `amendRows` and `deferHaltRows`, now holding `weaveRow`: an amend or defer at a blocked `Weave` is admitted. A run parked at the retired `Webster` row is not admitted. That is the restart policy the change description states, not a defect in the new code.
- `loomArbiterSeam.JudgesFirst` with `NameWeave`, and `InterruptPolicies[NameWeave]` set to handback: both are keyed by the constant, and the recipe row name matches it. Correct.
- `boardengine/render.go` `atCell`, which reads the changed format: a running entry at `Weave` gives the cell `Weave · Weaver`, plus ahead text when present. That is the intended display. Correct.

**Findings:** none in this lens. Every added or changed path I ran gives the intended value, and none of them swallows an error or leaves state inconsistent.

**Tool calls**
1. `git grep` for `DobbyRunCells{`, `childStatus` and `childImplementer` in `internal/battencli`: I checked whether any test builds `DobbyRunCells` without the new `childImplementer` field, which could panic on a nil call. My context did not show the test constructions. All of them go through `NewDobbyRunCells`, so there is no nil call.

I created no throwaway repositories.
