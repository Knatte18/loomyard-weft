---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "No test in internal/battencli drives DobbyRuns; the cases went into the existing hub test that does, TestDobbyRuns_ReadsTheLandOutcomeTheLandingCommitTheEndedEntryThePairAndTheMotifRecipe in internal/beamcli."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed else branch covers only a released task with no pending dependency, while the finding also names a task that starts or leaves the board. The episode ends for every listed entry that is no longer judged, and for every open episode whose slug left the board."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## What changed

- **F1** (`d60063012`): the Bouncer constructor's known-key list names `ApproveSeamKey`.
- **F2, F4, F6, F9** (`81d43c5a7`):
  - `BuildView` applies the plan-ahead bound to the open front task.
  - `countsAhead` takes the state record and exempts a run owned elsewhere.
  - A task held by `beam.max_runs`, the hub cap or an unread hub no longer counts toward the bound in the view.
  - The doc comments and `internal/dobbyengine/doc.go` say so, and the new rows are in `TestStartReady_PlanAhead` and `TestBuildView`.
  - F2's unverified fact: `openFront` reads only kind, `Front`, project and status, so it picks a front task with pending dependencies.
  - F4's unverified fact: an `UpdateState` call before the tick seeds `OwnedElsewhere`, and the green row shows the tick keeps it.
- **F3, F7** (`28a0306a8`):
  - The hub test asserts `AheadMarked` and `DependencyPending` for a marked entry and for unmarked ones.
  - `DobbyTasks` ends stale plan-ahead failure episodes.
  - F7's unverified fact: `EpisodeSet.Recover` logs nothing for a key with no open episode (`internal/logger/episode.go`).
- **F5** (`52caddd96`): a `TestDobbyTasks_PlanAhead` row whose dependency names an unknown recipe.
  F5's unverified fact: the fixture board reads an unknown recipe name, and the red check shows the judgment errors on it.
- **F8** (`150870b93`): the `lym beam status` help names the plan-ahead exception, the bound hold and the ready-ahead line.
- **F10** (`dea8bdba7`): a nested-block row in `TestWritesDiscussion`.
- **Self-check** (`701d76939`): the same wording brought level in `internal/battencli/cli.go`, `docs/overview.md`, the `planAheadRuns` comment and the status help.
- **Port race in `TestStartScriptInstallsAndStartsTheServer`** (the last commit): the verify run failed on `bind: address already in use`.
  The branch had not touched `internal/gatecli`.
  `freePort` releases the port before the listener binds it, and a failed bind still writes a state record with no farms.
  The test now picks another port when the record holds a bind cause, and the commit carries a `Loosened-Check:` line for the retry.
  With the first attempt forced onto a held port, the test logged the bind error, retried and passed.
  `TestFarmPair` also picks its moved port with `freePort`; it did not fail and is unchanged.
- **Comment wrapping** (`a20fd2b6b`): the gate found wrapped comment lines this round added in `internal/battencli/cli.go` and `internal/dobbyengine/starts.go`.
  They are now one sentence per line.
  The same wrap in `internal/dobbyengine/doc.go`, which the gate did not name, is fixed too.

### Red checks

All run with the covered code broken, and each reported as run and failed:

- `TestStartReady_PlanAhead/AnOpenFrontTaskStartingAheadIsHeldAtTheBound`: bound skipped for the front task; got `first passes = [fix]`.
- `TestStartReady_PlanAhead/ARunRecordedOwnedElsewhereDoesNotCount`: exemption removed; got `first passes = []`.
- `TestBuildView/AnOpenFrontTaskStartingAheadIsStillHeldAtThePlanAheadBound`: front block removed; view mismatch.
- `TestBuildView/APlanAheadStartEarlierInTheQueueCountsTowardTheBound`: `ahead++` removed; view mismatch.
- `TestBuildView/ATaskHeldAtThePlanAheadBoundTakesNoSlot`: held task made to take a slot; view mismatch.
- `TestDobbyRuns_ReadsTheLandOutcomeTheLandingCommitTheEndedEntryThePairAndTheMotifRecipe` (tier 1): `AheadMarked` assignment removed; got `aheadMarked:false`.
- `TestDobbyTasks_PlanAhead/AJudgmentThatDoesNotReadHolds`: `admits` made to admit on error; got `PlanAhead = true`.
- `TestWritesDiscussion/ADiscussedEntryPassesOverABlockNestedInAnUndiscussedGatedBlock`: only the innermost block read; got `true`.

### Verification

Tier 0 passed on the changed packages.
Tier 1 passed on `internal/dobbyengine`, `internal/battencli` and `internal/beamcli` before the self-check commit.
That commit changes comments, help text and a doc only, and tier 0 passed on those three packages after it.
The comment-wrapping commit changes comments only, and tier 0 passed on `internal/dobbyengine` and `internal/battencli` after it.
Tier 1 passed on `internal/gatecli` with the port-race fix.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, task-line wording in `internal/battencli/cli.go` left stale: fixed.
- fix-consistency, LOW, `planAheadRuns` comment omits the exemption: fixed.
- fix-consistency, LOW, `docs/overview.md` front-task line unqualified: fixed.
- fix-proposal, LOW, ambiguous "unless" clause in the status help: fixed.
- fix-affected-set, LOW, task-line wording in `internal/battencli/cli.go` (same as fix-consistency's first): fixed.
- fix-affected-set, LOW, `docs/overview.md` front-task line (same as fix-consistency's third): fixed.

## Disputed

## Deferred

## Rulings
