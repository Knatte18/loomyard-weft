```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (the code-scope lens).

**Decisions.** The record's `## Goal` has these points. The record has no `Added after Discussion` entries and an empty `## Rulings` section.

- **G1:** fold the tests that build a hub, pair, repository or worktree per test or subtest into a few ordered flows that build each once.
- **G2:** reuse one fixture across steps where a step resets only the state it asserts on, and a failed step ends its flow.
- **G3:** keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- **G4:** change no production code beyond what a shared fixture needs.
- **G5:** if the package starts few setups per test and a fold sheds little, say so and land only what clearly cuts cost.
- **G6 (Measure):** state processes, git calls and top-level tests before and after in the change description.

**Changes and what they trace to**

- **C1:** removes `TestCommand_RunsFromABeam`, `TestCommand_HereAdoptsTheSubjectOfItsWorktree` and `TestCheckCmd_FromABeamExitsZeroWhileOneRuns` from `adopt_integration_test.go`, with their imports (diff lines 1–147). Traces to G1. The removal of the now-unused imports is forced by that.
- **C2:** deletes `holdcheck_integration_test.go`, which held `TestHubHoldCheckDeps_DropBoltHoldLeavesNoBoltHoldEntry` and `TestHubHoldCheckDeps_FilledSeamsNameTheRerun` (diff lines 392–504). Traces to G1.
- **C3:** adds `beamhub_integration_test.go` with `TestBeamHubFlow`: one hub, the beam `b` and the pair `p`, and five ordered steps that each stop the flow on failure (diff lines 148–347). Traces to G1, G2 and G3.
  - Each deleted test's assertions return as one step:
    - the off-board refusal from `b` and the refusal naming the prime from `p`;
    - the `Check` and `Fix` seams naming the rerun;
    - the `--here` rows;
    - the check-lock `already_running`;
    - the `DropBoltHold` entries.
  - The move to package `adoptcli` is forced by C3, because the `hubHoldCheckDeps` seams are unexported.
  - The `Takeover: true` in the `--here` step is forced by sharing the fixture, because the step before it recorded `otherbox` as the owner.
- **C4:** `TestReadDeployState` builds one hub before the rows, runs the rows in order, and commits a landing config only when it differs from the previous row's (diff lines 348–391). Traces to G1 and G2. Dropping the rows' `t.Parallel()`, and the comment that says why, are forced by the shared hub.

**Each decision and the changes that build it**

- **G1:** built by C1, C2, C3 and C4. In my sweep of `internal/adoptcli/*_test.go`, the only hub build left is `TestAdoptIntegration_SecondCloneTakesOver` (`adopt_integration_test.go:51`, `:97`). It needs a two-clone shape and a task pair `alpha`, which no other test shares, and `summary.md` says so. The other tests build only `t.TempDir()` fixtures with no git; `gitkit` appears only in `testmain_test.go:22`. Nothing is left that a fold could take.
- **G2:** built by C3 (each step returns early through `if !t.Run(...) { return }`) and by C4.
- **G3:** built by C3 and C4. No assertion of the deleted tests is missing from a step. That the shared state leaves each assertion meaningful is the correctness lens's question.
- **G4:** met. The diff changes only `_test.go` files (diff stat: four test files).
- **G5:** does not apply, because the fold shed a lot (processes and git calls 587 to 453).
- **G6:** built in `summary.md`'s table: processes and git calls 587 to 453, top-level tests 24 to 20. `lym gate report` confirms both cost figures: the tier2 baseline holds 587 and the latest tier2 run holds 453, on host septim. The test counts agree with grep over `func Test`, which finds 25 at base and 21 at head; each grep count includes `TestMain`.

**Findings**

None. Every change traces to a goal point or is forced by one, and no goal point lacks a change that builds it.

Tool calls: none. Everything came from the inherited context. I created no throwaway repository.
