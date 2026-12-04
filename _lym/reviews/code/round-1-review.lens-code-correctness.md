```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each changed function or branch, run one concrete case through the code.

**Cases run**

- `placeRun`, bar branch (a `farm: false` tier under auto): records `local` with the bar as cause, prints nothing, returns not done. Correct.
- `placeRun`, early cause from `placeTier` (redial error, or `farmDependencies` cause): falls through the switch, records the cause with a nil choice, prints the cause unless cancelled. Correct.
- `placeRun`, `placed.code != 0` (cancelled call, or a refused local acquire): halts with no placement noted. Matches the old behaviour; nothing was placed. Correct.
- `placeRun`, farm grant then fallback: logs `farm`, then `local` with the fallback as cause, sets `startReported`, and `runWithSlots` acquires its own slots. Correct.
- `placeRun`, farm grant whose attempt is rerun here (`rerunAfterFarm`): the rerun's local record keeps the `farm` placement. Wrong (F1).
- `placeRun`, local grant on a first weighing that picked local: prints `localPickLine` with that weighing's figures. Correct.
- `placeRun`, local grant that arrives during a move to the farm (`endWait` returns a local grant): the record and line show the move's weighing, which picked the farm. Wrong (F2).
- `placeRun`, waiting locally when the farm goes down (`farmUp=false`), then the local grant: the line says the farm is no longer up. Wrong (F3).
- `placeRun`, waiting locally under hysteresis (farm finish earlier by less than a tenth), then the local grant: the line shows the farm finishing first while saying the choice keeps the run here. Misleading (F4).
- `placeTier` / `localPickLine`, nil choice: the first loop pass always weighs because `current == nil`, as does the pass after a redial resets `current`. So `last` is non-nil at every grant and there is no nil dereference. Correct.
- `weighMachines`, pool unreadable before the wait: the record is `{Machine: farm, FarmHost}` with zero figures and nothing marking the pool as unread. Defect (F5).
- `weighMachines`, pool unreadable while waiting: returns not weighed, so `last` keeps the earlier weighing. Correct.
- `notePlacement`, nil choice and nil `FarmQueue`: both guarded; the pointer to the parameter copy is safe. Correct.
- `Placement.Record`, nil `Farm` (farm not up): `FarmHost` is empty and `FarmQueue` nil; the zero finishes match `ChooseMachine`'s early return. Correct.
- `Placement.Record`, pinned to the farm while the farm is down: the record is `local` with `Pinned` true and zero figures. Consistent.
- `ChooseMachine`: the new fields are only added; the pick logic is unchanged. Correct.
- `placed`: the choice is carried on the grant and fromFarm-error paths; the code path returns none. Correct.
- `runGreenAware` defer and `writeRecord`: placement is cleared after each run. The carried, empty-scope and blocked records carry nil; the build step records the tier's placement. Correct.
- `roundedSeconds` with 0: 0s. Correct.

**Findings**

- **F1** — LOW, design. `internal/gatecli/farmroute.go:187-189` with `:410-436`.
  A farm attempt that is rerun once here writes its local rerun record with `Placement.Machine` "farm".
  The `PlacementRecord.Machine` comment says it is the machine the run took its slots on (`internal/gateslot/chooser.go:109`).
  Evidence: `e.placement` is set to farm before `runFarm` and is never re-noted before `rerunAfterFarm` → `report` → `writeRecord` (`run.go:811`).
- **F2** — MEDIUM, design. `internal/gatecli/farmchoice.go:111-115`, `internal/gatecli/farmroute.go:195-197`.
  When a local grant arrives while the wait moves to the farm, the run is kept with `last` = the weighing that picked the farm.
  The record then holds `Choice.Machine` "farm" with an empty cause, which its comment says means "the weighing alone decided" (`chooser.go:111`).
  The stderr line says the machine choice keeps the run here, quoting figures where the farm finishes first.
  So the reason printed is false: the run stayed because a grant beat the move.
- **F3** — LOW, design. `internal/gatecli/farmchoice.go:136-140,347-348`.
  A run that started waiting here on a weighing with the farm up, after which the farm dropped (`farmUp=false`), prints "the farm is no longer up" when its local grant arrives.
  The figures that started the wait are replaced by a farmless zero weighing (`ChooseMachine` early return, `chooser.go:198-199`), so the record loses the pick that placed the run.
- **F4** — LOW, design. `internal/gatecli/farmchoice.go:350-353`, `chooser.go:217-223`.
  Under hysteresis a run waiting here stays even when the farm's finish is earlier by less than a tenth.
  The line then prints a farm finish below the local one as the choice's reason, and neither the line nor the record says the move margin kept it.
- **F5** — LOW, design. `internal/gatecli/farmchoice.go:193-194`.
  When this machine's pool cannot be read before the wait, the record is `ChoiceRecord{Machine: farm, FarmHost}` with zero finishes and no cause.
  A later read sees a farm pick on 0 s against 0 s and cannot tell that an unread pool decided it; only a Warn log line says so.
  If that farm request then fails, the local placement carries this record too.

Tool calls: none; the inherited context held every definition the cases needed.
Throwaway repositories created: none.
