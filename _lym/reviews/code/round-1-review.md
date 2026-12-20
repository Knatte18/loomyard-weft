---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/adoptcli/beamhub_integration_test.go:45
    summary: The step name AnAdoptFromABeamOrATaskPairRefusesASlugOffTheBoard misnames its task-pair row, which asserts the refusal to run outside the prime or a beam, naming the prime, and not an off-board refusal.
    fix: "In internal/adoptcli/beamhub_integration_test.go line 45, rename the step to AnAdoptFromABeamRefusesASlugOffTheBoardAndOneFromATaskPairNamesThePrime, so the name states both rows: from b the error holds \"is not on the board\", and from p it names the prime, because resolveCall (cli.go:96) refuses a call outside the prime or a beam. Change nothing else in the step."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/adoptcli/beamhub_integration_test.go:30
    summary: The TestBeamHubFlow doc comment says each step builds on the pause entries earlier steps left, but only the last step plants pause entries and no step reads them afterwards.
    fix: "In the TestBeamHubFlow doc comment (beamhub_integration_test.go lines 29-31), change \"on the board entries, owners, holds and pause entries the steps before it left\" to \"on the board entries, owners and holds the steps before it left\"."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/adoptcli/deploy_integration_test.go:37
    summary: The TestReadDeployState doc comment says the prime is one commit ahead of the commit before its head, which is true of any commit and does not say what the setup builds.
    fix: "In internal/adoptcli/deploy_integration_test.go line 37, replace the first doc line with: \"// TestReadDeployState reads the deploy state over one hub whose prime gains one commit on top of the commit it was copied at.\" Keep the second line unchanged."
---

### [LOW] The first flow step's name misdescribes its task-pair row

**Location:** `internal/adoptcli/beamhub_integration_test.go:45`

**Issue:** The step runs `lym adopt ghost` from the beam `b` and from the task pair `p`.
From `b`, the call reaches the board check at `adopt.go:247` and is refused with "is not on the board".
From `p`, `resolveCall` refuses the call before any board read, through `battencli.ResolveBattenPrime` (`cli.go:105`).
That refusal names the prime, which is what the row asserts (`` `"`+primeName+`"` ``).
The step name says both rows refuse a slug off the board, so a reader of a failure on the `p` row is led to the wrong rule.
The deleted test's name, `TestCommand_RunsFromABeam`, carried the right rule.

### [NIT] The flow's doc comment names pause entries as state later steps build on

**Location:** `internal/adoptcli/beamhub_integration_test.go:30`

**Issue:** `DropBoltHoldLeavesNoBoltHoldEntry` plants the only pause entries, and it is the last step.
No step builds on them, so the comment's list of shared state holds one item too many.
The change description repeats the same list, and its next point says so correctly: the pause-record step runs last.

### [NIT] The deploy test's doc comment states a tautology for its setup

**Location:** `internal/adoptcli/deploy_integration_test.go:37`

**Issue:** "one commit ahead of the commit before its head" is true of every commit.
The setup that matters is that the prime gets one commit (`head`) on top of the copied commit (`old`), so a build at `old` reads as behind and a build at `head` does not.

## Holistic review

- Against the goal:
  - The diff folds the five hub-per-test tests that shared one shape into `TestBeamHubFlow`.
  - It moves `TestReadDeployState`'s rows onto one hub.
  - It changes only test files.
- `lym gate report` confirms the change description's cost figures for `internal/adoptcli` at tier2:
  - the baseline holds 587 processes and 587 git calls;
  - the latest run, measured on septim, holds 453 of each.
- `func Test` counts are 25 at the merge base and 21 at head, counting `TestMain`, which matches the description's 24 and 20.
- Every assertion of the deleted tests returns, unchanged, in one step of the flow.
- I ran each step against the state the earlier steps leave:
  - Step 1 refuses before any write.
  - Step 2's `Fix` at the limit writes no hold or task (`fixloop.go` limit branch).
  - Step 3 needs `Takeover` to replace `otherbox`, and it reaches the same `owned_here` branches of `hereRequest` as the original did.
  - Step 4's root path does not read `b`'s entry or owner.
  - Step 5's exact assertion can only fail on stray state, never pass because of it.
- `TestReadDeployState` decides each row from its own config.
  - `seeded` starts empty, so a row run alone commits its own landing config.
  - A failed seed leaves `seeded` unchanged, so the next row seeds again.
  - The Bolt commits do not move the prime's `old` or `head`.
- Scope:
  - No other test in the package builds a hub, pair, repository or worktree. Outside `testmain_test.go`, the other tests use `t.TempDir()` fixtures with no git.
  - `TestAdoptIntegration_SecondCloneTakesOver` keeps its two-clone shape, and the description says why.
- `docs/research/no-fake-other-modules/loom-landing.md:166` names the deleted `holdcheck_integration_test.go`.
  It is a dated inventory of the study read from tree `248543129`, and the diff neither acts on nor declines its verdict, so PATTERN-research-preamble asks for no update.
  The `docs/research/speed/` files that name the deleted tests are measurement reports.
- Merge danger `two-way`, blast radius `tests`: the diff changes no record, config meaning or outward push, so both calls hold.

## Rejected

- lens:code-correctness F1 says `HereAdoptsTheSubjectOfItsWorktree` fails when run alone with `-run`, because only the step before it seeds the board entry `b`. Rejected:
  - The board entry asks for ordered flows in which a failed step ends the flow.
  - `TestBeamHubFlow`'s doc comment states that each step builds on the board entries the steps before it left.
  - A step that leans on an earlier step's state is the fold's design, not a defect.
  - The step still reaches the `--here` branches the original reached when the flow runs.
- Moving the command steps from `adoptcli_test` to `adoptcli` is not a test-convention breach. The flow's hold-check seams (`hubHoldCheckDeps`) are unexported, so one flow over one hub must live in the internal package.
- The description gives no source for its before and after figures. That is no finding: the record defines the sources, and `lym gate report` bears out both figures.

## Focus departures

- "Measure section of the record: does the change description, or the commit message of 380589f9e, state processes, git calls and top-level tests before and after, and is that where the record asks for it?"
  - I checked the figures against `lym gate report`'s package_costs rows: the tier2 baseline and the latest tier2 run.
  - I did not open a farm run's own log to confirm that the 453 figure came from the one `--host farm` call the record names.
  - The latest tier2 row was measured on septim, and no lym verb I ran names which call produced it.
