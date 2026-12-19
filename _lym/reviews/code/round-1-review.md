---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/ideengine/spawn_scenario_integration_test.go:464
    summary: The step named "spawn skips a tracked .vscode on a task pair" runs on a pair that earlier steps marked a beam and stripped of its origin record, so its name and the checkSkipsTrackedVSCode doc describe a state the step never runs on.
    fix: "Keep the step where it is: run earlier, its committed tasks.json would make every later Spawn on the pair skip .vscode, because writeVSCodeConfig in internal/ideengine/spawn.go returns early on a tracked tasks.json. Rename the step at spawn_scenario_integration_test.go:464 to say what it runs on, for example \"spawn skips a tracked .vscode on the pair the beam steps left\". In the checkSkipsTrackedVSCode doc at internal/ideengine/spawn_clean_integration_test.go:151-155, add that off the prime the pair is a marked beam whose origin record an earlier step removed, so Spawn reads it as a task and launches its bare anchor folder."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/ideengine/spawn_scenario_integration_test.go:391
    summary: The SubdirectoryAnchor group and the --reset clone check each build a hub of their own, but each runs only when every earlier step on the other hub passed, so one failure there hides rules that do not depend on it.
    fix: "In internal/ideengine/spawn_scenario_integration_test.go, call t.Run(\"RepoRootAnchor\", ...) at :391 as a plain statement, without the surrounding `if !... { return }` at :391 and :472-474, so SubdirectoryAnchor runs whatever RepoRootAnchor returns. In internal/ideengine/workspacefile_integration_test.go, move `t.Run(\"CloneResetCountsOnlyTheEditorFilesTheBuilderDoesNotName\", checkCloneResetCountsTheEditorFiles)` from :361 to just after `installWorkspaceBuilder(t)` at :149, before the first gated step. Its own t.Cleanup(SetWorkspaceBuilder(nil)) and installWorkspaceBuilder cleanups restore the outer builder in LIFO order when the subtest ends. Change the doc line at :144 from \"A last step covers\" to \"A first step covers\", and change the summary's \"The `--reset` clone check is its last step\" in _lym/landing/summary.md to match. Unverified: that each moved check still fails once the code it covers is broken; the move changes no assertion."
---

### [LOW] The tracked-skip step's name says task pair, but it runs on a degraded beam

**Location:** `internal/ideengine/spawn_scenario_integration_test.go:464`, with the doc at `internal/ideengine/spawn_clean_integration_test.go:151-155`.

**Issue:** All task and beam steps now share `shared-pair`.
`checkBeamOpensBeamWorkspace` marks it a beam (`spawn_hub_integration_test.go:390`).
`checkBeamWithoutReadableOriginOpensBareFolder` then removes its origin record and leaves it removed (`:476`, `:512`).
By the time "spawn skips a tracked .vscode on a task pair" runs, the pair is no task pair.
Spawn takes the task path only because its beam check finds no record.
The rule the step names is still exercised, since the tracked skip in `writeVSCodeConfig` is the same for every slug.
The step name and the doc are what is wrong.
Both lenses raised this; affected-set rated it MEDIUM design.
It is kept at LOW consistency because no assertion loses its meaning.

### [LOW] Separate-hub groups are gated behind the other hub's steps

**Location:** `internal/ideengine/spawn_scenario_integration_test.go:391`, and `internal/ideengine/workspacefile_integration_test.go:361`.

**Issue:** The change description says a failed step ends its flow so later steps never run on an unknown state.
`SubdirectoryAnchor` builds its own hub with `hubforge.NewHub`.
The clone check builds its own one-repository hub with `hubforge.NewOneRepoHub`.
Neither reads state the gated steps leave, yet each is skipped when any earlier step on the other hub fails.
A failure there then hides the anchored seed-and-open rule, or the clone-reset counting rule, until it is fixed.

## Focus notes

- **Shared state in the Spawn steps.** I ran `lym gate test --tier tier1 ./internal/ideengine` on this tree (farm host septim): 59 discovered, 59 passed, every `RepoRootAnchor` step included.
  `checkTaskSlugOpensBareFolder` and `checkSkipsTrackedVSCode` remove the pair's `.vscode` before their absence checks.
  `checkBeamWithoutReadableOriginOpensBareFolder` removes the beam file first, since b519421ae.
  The `wantExclude` pair runs in the order the base ran it, over the same repository-wide `info/exclude`, so the fold adds no new dependency between those two steps.
  Only F1 remains.
- **Workspace fold.**
  - The base's unreadable-settings check ran on a fresh hub. The new step removes the settings file and the lock file left by earlier steps before it plants the directory, so its checks for no entries, no lock and no file still start from none.
  - RemoveLocal on a beam becomes Remove. `RemoveLocal`'s own doc says it makes every refusal of removal. Both regenerate through the core that drops a marked beam file, so the rule holds.
  - The anchor change now commits `sub/.keep` on the `b-task` branch rather than on the prime. `BeginAnchorChange` is reached the same way.
  - The failed Remove and the Checkout rollback both pass over the earlier steps' leftovers.
- **Menu fold.** "excludes main" now asserts the exact listing, and "numeric selection" asserts the launched path and the board title, so dropping the launch from "excludes main" loses no rule.
- **Measure.**
  - The after figures, 597 processes and 597 git calls, are `lym gate report`'s tier2 `latest` for `internal/ideengine`. They come from the passing call that started at 21:16:59 on septim. b519421ae, the HEAD, was committed at 21:15:51.
  - The before figures, 1073 and 1073, are the tier2 baseline counts.
  - `pattern/PATTERN-test-speed.md` says the counts do not depend on the machine. It also says a landing lowers a baseline the package beats, so leaving the baseline to the landing meets the Goal's item and needs no departure.
- **Claims.** I checked these claims against the base and the diff, and each holds:
  - The flow adds four pairs where the old tests added nine.
  - The menu adds two worktrees where it added five.
  - The package goes from 11 top-level tests to 8, `TestMain` not counted.
  - The old test names in `docs/benchmarks/test-package-cost-ranking.md` sit in a measurement report, so they are not wrong.

## Rejected

- affected-set LOW: the change description's claim that Remove and RemoveLocal share refusals and regeneration. `RemoveLocal`'s doc at `internal/fabricengine/remove.go` says it makes every refusal of removal, and both reach the regeneration core that drops a marked beam file; the difference is the lock wait, which the claim does not deny.
- code-correctness, the second half of its finding 2: that the `checkSkipsTrackedVSCode` comment "no ignore rule" is false because the shared `info/exclude` still holds `/.vscode/`. In the live tier1 run, the step whose `wantExclude` is false passed on the same pair's exclude path right after the step that writes the line. So the claim that the line stays in that file is unproven, and no finding rests on it.
