```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with a concrete input, including failure paths.

**Per function or branch: the case I ran, and the result**

- `stopclass.Decide`, unread level (`Read: false`, with an override present): returns `row.halts`. Correct.
- `stopclass.Decide`, read at `full` with `note-to-task@full: operator` and no unread place: the override is allowed and returns `operator`. With an unread place it returns the narrowest allowed verdict, `operator`. Correct.
- `stopclass.Decide`, read with an unknown level such as `"off"`: `shipped` panics. Callers only reach it with a read level. Correct by contract.
- `stopclass.AllowedOverrides` on four cells: `release-draft@halts` gives `[operator]`, `release-draft@full` gives `[operator orch]`, `intake@full` gives `[operator]`, `cancel@off` gives nil. Correct.
- `stopclass.ReadStampedLevel` on `off`, `false`, `true` and `on`: the first three give `halts, true`; `on` gives `"", false`. Correct.
- `autonomyengine.stripStamp` on `"x; autonomy: off"`: cut. On `"x; autonomy: maybe"`: kept. Correct.
- `dobbyengine.retiredAutonomyCell` on three entries: `queue-move@off: orch` is retired; `release-draft@halts: orch` is retired; `release-draft@halts: operator` is not. A name with no `@` gives false. Correct.
- `planCellFold` on `{task-from-note@full: operator, darn-from-triage@full: orch}`: gives `note-to-task@full: operator`, both sources unset. Correct.
- `planCellFold` on `{task-from-note@halts: orch}`: the source is unset and no target is written. Correct.
- `planCellFold` on `{note-to-task@full: orch}` held: it is unset. Correct.
- `planCellFold` on `{darn-from-triage@full: lym}`: `lym` is not in `verdictStrictness`, so `stricterVerdict` ranks it -1 and it wins. The drop test skips verdicts outside the ranking, so `note-to-task@full: lym` is **written**, and `CheckAutonomyCells` then refuses it. Wrong — finding 3.
- `planCellFold` where a closed folded row sorts before the target (for example `motif-from-note@full` before a held `note-to-task@full`): the later default branch overwrites the result with no strictness check. The old check refused those rows' overrides, so a hub could not hold one. Not reachable in practice.
- `applyCellFold` with every entry unset: writes `autonomy_cells: {}`. Correct.
- `ReinterpretAutonomyTwoLevels` with nil bytes (no hub file, `RunsWithoutFile`): no mapping, so it flags the no-level line and the three fixed lines and writes nothing. Correct.
- `RenameWorktreeValues` on `autonomy: false` plus a `task-from-note` cell: runs `Unset` then `Set`; covered by `TestEnsure_StaleWalk`. With no pairs and no unset it returns no lines, as before. Correct.
- `CarryAutonomyLevels` on a local file holding `off`, then the prime's local file holding `off`: the first is rewritten; the prime's is flagged. Correct.
- `DropJudgeAskParentFalse` on `nil`, on `judge_ask_parent: "false"` (a string) and on `false` (a boolean): nil passes through, the string is kept, the boolean is dropped. Correct.
- `DropProfileJudgeAskParentFalse` on a block whose drift map holds only `judge_ask_parent: false`: leaves `drift: {}` behind, while the run_settings drop deletes the emptied map. Harmless.
- `DropRunSettingsJudgeAskParentFalse` on nil settings: no panic; returns settings unchanged with no line. Correct.
- `CarryJudgeAskParentDefault` on an empty local file: nil values, so it is skipped. On the prime holding `false`: flagged. On a worktree holding `false`: unset. Correct.
- `applyReinterpretations` on a marked change, an applied change and a change whose `Rewrite` errors: the marked one returns no carry, the applied one returns its carry, and the error returns nil carries. Correct.
- `reconcileHubWide`: no error is returned after `PullThenCommitWritten` lands, so the carries reach the caller. Correct.
- `carryMovedRunSettings` when `accountLettersForRename` fails (for example `FileUncommitted`'s git call fails): it returns before the entry carries run. The marker is already committed, so the carry is lost, and the log says it will be retried. Wrong — finding 1.
- `carryMovedRunSettings` when `RewriteEntrySettings` fails: the specific warning is logged. Correct, as documented.
- `carryLocalLayers` on the first walk under this build: the carry runs and its marker is written. On a later walk: skipped. Correct.
- `intakeStep` with `level=full` and the cells reader's `AutonomyWithRefusal` reading `Read=false` in the same tick: `Overrides` and `Unread` come back nil, so the step answers `module` and ignores an operator override it could not read. Wrong — finding 2.
- `tidyRemovesNotes`: same case and same result as `intakeStep`. Wrong — finding 2.
- `NoteView.moduleTakes`, `covered`, `sweepTakes`, `triageGroups`, `postTriage`: a note at `full` with an operator override goes to the proposing line at `full`; a note at `halts` goes to the proposing line. Correct.
- `startTriageAgent`: always lists three writes, plus the release write where `triageReleases` holds. Correct.
- `triageHandOnLine`: `triageLine(true, …)`. Correct.
- `deliversBatched` with `OrchWakeBatched=""`: false. With `"landing"` and class `landing`: true. Correct.
- `RaddleModeAt` on false, true and an error: gives `parent`, `auto`, and the error. Correct.
- `DriftVerify.runJudgeSession` and `askToRepeat` with `JudgeAskParent=false`: no ask is made, so nothing ends unanswered and there is no halt. Correct.
- `boardengine.intakeText` with root `full` and an `intake@full: operator` override: still renders "automatic". Wrong — finding 4.
- `checkTaskSetting` on `autonomy: off`: refused with "renamed halts". Correct.
- `LookupAutonomy` on a refused value: returns `halts` with the error. Correct.

**Findings**

1. **MEDIUM, design.** `internal/hubreconcile/walk.go:565-570` (`carryMovedRunSettings`). When `accountLettersForRename` fails, the function logs and returns before the `carries` loop. The `drift-judge-ask-parent-default` marker was committed in the hub-wide write, so no later walk reruns that carry. Board entries keep `drift.judge_ask_parent: false`, which now stops the judge from asking the parent at every level. The warning's way forward says "the next verb that loads a reconciled config retries the carry", which is false for the entry carries. The `not retried` warning added at lines 599-602 covers only the `RewriteEntrySettings` failure, not this one. Evidence: `walk.go:565-570`, `walk.go:581-585`, `accountletters.go:60-69`.

2. **LOW, design.** `internal/beamcli/dobbyintake.go:95-100` (`autonomyCellsReader`). It drops `reading.Read`. When the second read of the chain fails while the level read in the same tick succeeded, the cells come back with no overrides and no unread place. `intakeStep` and `tidyRemovesNotes` then answer the shipped `module` verdict instead of the narrowest one, so an operator override on `intake@full` or `tidy-remove-note@full` that did not read is ignored. Its own comment says an unread place answers the narrowest verdict. Fix: when `!reading.Read`, return an `UnreadPlace`. Evidence: `dobbyintake.go:95-100`; `intake.go:85`; `tidy.go:351`.

3. **LOW, design.** `internal/dobbyengine/autonomyfold.go:349-363` and `:378-393` (`planCellFold` with `stricterVerdict`). A folded-row cell whose verdict is outside `operator`/`orch`/`module`, such as `darn-from-triage@full: lym`, ranks as strictest. The drop branch skips it, so the fold writes `note-to-task@full: lym`. Left alone, `retiredAutonomyCell` would have skipped that leftover and it would block nothing. After the fold, `CheckAutonomyCells` refuses it, which blocks config writes. That contradicts D10's "a cell whose … verdict D4 no longer allows, goes". Evidence: `autonomyfold.go:80-84`, `autonomyfold.go:353-354`.

4. **LOW, design.** `internal/boardengine/beammodes.go:387-389` (`intakeText`). The diff makes `intake@full` overridable to `operator`, but this line asks `Decide` with no cell overrides. A root with that override still renders the intake row as "automatic", while the dobby lists nothing. Evidence: `beammodes.go:388`; `stopclass/cells.go:150`.

Tool calls: one Bash call that read `walk.go:330-362` (does `reconcileHubWide` have an error path after the commit that would drop the carries?), `dobbyintake.go:70-100` (the level reader next to the cells reader), and `accountletters.go` `accountLettersForRename` (can its failure path be reached). My context held none of those spans. I created no throwaway repositories.
