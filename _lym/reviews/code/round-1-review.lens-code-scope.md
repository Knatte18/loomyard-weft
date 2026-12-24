```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the goal points of the board entry, and every goal point to the change that builds it (lens code-scope).

The record holds no `Added after Discussion` entries.

## Per change

| Change | Traces to |
|---|---|
| `battenshed/primewaits.go`, `battencli/primeeffects.go`, and the Land row and `landfriction.go` calling them | Takes and Exports (shared clean wait, pull and push wait) |
| `CommandEnv`, `HubLock` and `PrimeHead` exported | Forced by D4 steps 3, 6 and 7 |
| `actionengine/runner.go` | D4 |
| `actionengine/record.go` | D5 (run record) and D4 step 1 |
| `actionengine/keeper.go`, settling side | D5 |
| `actionengine/keeper.go`, `StartNext` | D3 |
| `boardReason` (path stripping, 400-character cap) | Forced by D5: the failure reason goes onto the shared board |
| `actioncli` (hidden verb, detached launch, own scope, hub wiring) | D4 and Exports |
| `boardengine/actionrun.go` (`StartNextAction`, `SettleAction`, `NextAction`), `actionRunWrite` and the guard bypasses | D3, D5, D6 and Exports |
| `ActorLym` as event actor, event keys, replay fields, run-lock comment | Forced by the new entry fields and D5's "lym's own write" |
| Clearing the last run's facts on a release | Forced by D5 and D9 (the row shows the current run) |
| Commit, time and failure on the row (`actionview.go`, `view.go`, `board.html`, `hubview/boardpanel.go`) | D9; the failure text follows from D5 |
| `prune.go` with the 7-day keep | D9; the move out of `store.go` is forced by the file-length ratchet |
| `dobbyengine/actions.go` and its call in `loop.go`; `beamcli/dobbyactions.go` | D3, D5 and Takes (files of their own) |
| `RoleActionRunner` and the spare in `EndSubject` | Takes and Exports |
| `lymdirs` and `fabriclayout` path names | Forced by D5's run directory and `PATTERN-lym-files` |
| `cmd/lym` (registration, wakeup list, sandbox exclusion, ratchet) | Forced by the new module |
| `PATTERN.md`, `pattern/`, `docs/`, package docs | Declared PATTERN changes, or forced |
| Tests | Forced |

No change traces to nothing.

## Per goal point

| Goal point | Built by |
|---|---|
| Takes: seam, own files, `runproc` spare, `RunTied` | Built |
| D3: dependencies, park, no other action running, release order | `NextAction`, `StartNextAction` |
| D3: hub pause, owed catch-up, replaced binary, front task | `actionStep`, `StartNext` |
| D3: no adopt hold stands | **Partly built, finding 1** |
| D3: status `running` with run id and machine; script gone from the config fails | `StartNextAction` |
| D4: steps 1 to 8 without the stop mark | `runner.go` |
| D5: record, tolerant reading, stray script, each settling row in scope | `record.go`, `keeper.go` |
| D5: settling on each tick | **Partly built, finding 2** |
| D6: start only on a stamp naming the script, else draft | `StartNextAction` |
| D9: commit and time on the row, 7-day prune | `actionview.go`, `prune.go` |
| Exports | Built |

Rightly left out, as later parts: the stop mark, `replaces_lym` and the held-task edge. Hibernate's wait reason still reads "the land lock is held". The record's Constraints section asks for the action's name there, but the Goal does not deliver it here, so I raise no finding.

## Findings

**1. BLOCKING, class `design`. The start does not check D3's "no adopt hold stands".**
- **Location:** `internal/actionengine/keeper.go`, `StartNext` (also `internal/dobbyengine/actions.go`, `actionStep`).
- **Gap:** The dobby's `adoptHolds` is true only while another machine owns the subject and this machine wrote the hold (`internal/dobbyengine/handover.go:64`). A hold on the board while this machine owns the prime does not set it. Examples are a hold that stands until an adopt's check is green, or an adopt-fix hold.
- **What the start reads:** `readBoard` reads the owners but passes no hold on (`internal/actioncli/hub.go`). `StartNextAction` ignores `store.holds`.
- **What the others do:** The runner does check, through `owners.HoldOf(slug)` (`internal/actioncli/hub.go:146`). A task's view reads the same `HoldOf` (`internal/battencli/dobbyreads.go:869`).
- **Effect:** Under such a hold the dobby starts the action. The runner takes both locks, pulls the prime, and ends as "not started". The action is then released and started again on a following tick, over and over, for as long as the hold stands.
- **Fix:** Carry the hold in `Reading` and refuse the start on it. Judging it under the board's write lock in `StartNextAction` as well closes the race.

**2. MEDIUM, class `design`. Settling does not happen on each tick, as D5 asks.**
- **Location:** `internal/dobbyengine/loop.go`, `tick`, the `actionStep` call.
- **Gap:** The step runs only inside `if scheduling`. An owed catch-up (for example while origin is unreachable), a standing anchor move and the adopt hold therefore stop the settling too. An error from `drivePasses`, `tearDownLeftovers`, `settleParkedRuns` or `resumeParkedRuns` returns before it.
- **Contradiction:** D3 lists these holds for the start alone. The comment on `actionStep` says every hold "holds the start alone", but `tick` never reaches the step while a catch-up is owed at its start.
- **Test:** The `AnOwedCatchUp` row in `internal/dobbyengine/actions_test.go` calls `actionStep` directly, so it passes on a path `tick` does not take.
- **Effect:** A finished action stays `running`, and a dead runner's stray script runs on, until scheduling resumes.
- **Fix:** Settle outside the scheduling block and keep only the start inside it.

## Tool calls

1. A grep for the readers of the board's holds, `readyToStart` and `UnderAdopt`. My context lacked how a task's start sees an adopt hold, which finding 1 needed.

I created no throwaway repository.
