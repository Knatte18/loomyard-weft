---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed route kept loom.code.hard_max_bounces and appended a note naming the profile key. Raising that key cannot change a cap the profile sets, since the profile's value wins at every read. The route now raises the cap in the profile itself, with lym config profiles --set <profile>.<recipe>.loom.code.hard_max_bounces=<n>, and names the gate.risk key that picked the profile. The recipe comes from the run's seed, read in the circling hard-cap closure."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "The proposed wording said every verb on the full wiring fails on an unknown profile. The profile is looked up only once the change ranks at the level that names it, so the text now says the verbs fail once the change ranks at that level. The first bullet of To check by hand and the Design decisions bullet carry it."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Round 1 fixer-report

A gate then refused four comment lines that wrapped at a fixed column or ran to 120 characters, in `internal/loomcli/doc.go`, `riskbudget.go` and `riskbudget_integration_test.go`.
A fourth commit breaks them at sentence and clause boundaries, one sentence per line, and changes no code.
The gate then refused the two-line comment on `TestWithRiskBudget_RanksAMovedFileByBothPaths` as wrapped.
A fifth commit puts it on one line under the length limit.

Fixed in five commits, the fourth and fifth being those comment repairs.
`c1173eefe` holds F1, F2, F3, F4, F7, F9, F10, F11, F12, F13, F14 and F15, since their changes share files.
`dae543b85` holds F8, which shares none.
`52ed2abec` holds the changes the self-check made.
F5 and F6 are `decision`-class findings and went to the parent.
The report leaves them out.

## What changed

- **F1.**
  `codeBudgetZero` lays the risk level's budget over the loaded config through `withHubRiskBudget`, before it reads the soft cap.
  `withHubRiskBudget` loads gate.yaml at the call, and an absent file names no profile.
  A tier1 test pins the off check over an empty, a Markdown-only and a high-risk change.
- **F2.**
  `perchHardCap` takes the run's recipe and, for the Code-Review perch, lays the same budget before it reads the caps.
  The way forward raises the cap in the profile when the profile sets it, as the entry above says.
- **F3.**
  `withRiskBudget` ranks the change from `ChangedPathsBothSides`.
  `TestWithRiskBudget_RanksAMovedFileByBothPaths` moves `core/c.go` to `moved.md` on a pair whose base holds `core/c.go`.
- **F4.**
  A failure to read the base, open the fabric or list the paths logs a Warn and keeps the run's budget.
  The unknown-profile refusal is unchanged.
  The `withRiskBudget` doc comment, the loomcli `doc.go` Risk budget paragraph and the change description say so.
- **F7.**
  `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` wires a darn run over a high-risk change and asserts the Code-Review segment holds budget 3 under hard cap 4.
- **F8.**
  `TestGateTest_Scopes` gains a row with `risk.high_paths [core/*]` and an edit to `lib/lib.go`.
  It asserts the changed package alone, and that no widening line prints.
- **F9.**
  The unknown-profile refusal is built in `withRiskBudget` from `profiles.ByName` and names the `gate.risk` key and `lym config gate`.
- **F10.**
  `ApplyCodeBudget` returns an error for a negative value and for a value that is neither null nor an integer.
  `withRiskBudget` names the profiles key and the way forward.
  `TestApplyCodeBudget` gains rows for -1 and "3".
- **F11.**
  `runprofile.Profiles.Block` returns a recipe's block and refuses one held under the recipe's former name.
  `Settings` and `withRiskBudget` both read it.
- **F12.**
  `TestLoadConfig` gains a row that loads all four `risk` keys.
  `TestWithRiskBudget_FollowsTheTaskChange` gains a standalone step.
- **F13, F14.**
  The change description's wording and its blast radius (`hub`) are fixed.
  It also names the new tests and the three readers of the budget.
  `lym loom validate-description` passes.
- **F15.**
  Each `lym loom step` is a child process of the driver's loop (`internal/shedverbs/loop.go`), and each wires afresh.
  Only `lym loom run` keeps the wiring it started with.
  The loomcli doc, the runprofile doc, the `withRiskBudget` comment and the change description say so.

## Red-checks

Each check broke the code the test covers in the working tree, ran the test through `lym gate test`, saw it fail, restored the code and saw `git diff` empty before the next commit.

- `TestApplyCodeBudget` rows for -1 and "3": the value check loosened to `!isInt && number < 0`. Both rows failed.
- `TestLoadConfig` risk row: the `low_paths` yaml tag set to `-`. The row failed with a `LowPaths` diff.
- `TestGateTest_Scopes` non-matching row: the `RiskOf` comparison made never true. The row failed, since the scope widened to `./lib ./user`.
- `TestWithRiskBudget_RanksAMovedFileByBothPaths`: `ChangedPaths` in place of `ChangedPathsBothSides`. It failed with budget 0, 1.
- `TestWithRiskBudget_FollowsTheTaskChange` standalone step: a standalone run made to read a `core/x` change. It failed with 4.
- `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget`: the `codeBudgetZero` overlay, the wire call and the circling overlay each removed. Its off-check, segment and hard-cap assertions failed.
- The self-check's changes were broken in a second round, with the first three of these failing as named:
  - the wired-off override of `CodeReviewOff`;
  - the circling hard cap read from the layered config in place of the overlaid one;
  - the hard-below-soft check;
  - the unreadable-change degrade.

  `TestWithRiskBudget_FollowsTheTaskChange` and `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` failed on all four.

## Self-check

Four forks returned; their reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, MEDIUM: under `lym loom run` the off check and the engine read different budgets. Fixed with own change: a process that wired Code-Review off keeps the check reading it off. The fork's direction of harm was reversed: an off reading enforces the caps, so only a check reading on while the engine runs off was a hole.
- fix-consistency, LOW: the `withHubRiskBudget` comment named another symbol. Fixed.
- fix-consistency, LOW: the runprofile doc said a run reads the budget whenever it wires. Fixed.
- fix-code-correctness, MEDIUM: the circling assertion did not pin the cap, since the layered cap equalled the profile's. Fixed: the fixture holds a local hard cap of 9.
- fix-code-correctness, MEDIUM: the same off-check divergence under `lym loom run`. Fixed, as above.
- fix-proposal, MEDIUM: the change description said an unknown profile fails every verb on the full wiring. Fixed, as F13's entry says.
- fix-proposal, MEDIUM: the same off-check divergence. Fixed, as above.
- fix-proposal, LOW: the overlay skipped the rule that the hard cap is not below the soft one. Fixed: `withRiskBudget` refuses such a block, and the test covers it.
- fix-proposal, LOW: F12's degrade paths of `highRiskChange` are untested. Disputed, `every fix worse`: see Disputed.
- fix-affected-set, MEDIUM: the same off-check divergence. Fixed, as above.
- fix-affected-set, LOW: F12's untested degrade paths. The `withRiskBudget` unreadable-change branch is fixed with a test. The `highRiskChange` part is disputed, as above.

## Disputed

- The `highRiskChange` degrade paths, from the fix-proposal and fix-affected-set lenses, ground `every fix worse`.
  A test of the no-parent and unreadable-diff paths would pass with those paths broken.
  Both paths leave the base unreadable, so the diff scope falls back to whole either way (`internal/gatecli/scope.go:315`, `diffBaseGroups`).
  A `highRiskChange` that returned true on those paths changes no tier invocation and prints no line.
  Under the red-check rule such a test covers nothing.

## Deferred

None.

## Rulings

None reached this round.
