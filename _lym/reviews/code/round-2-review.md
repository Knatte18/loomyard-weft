---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: consistency
    location: internal/loomcli/sharedbootstrap.go:501
    summary: "wireLanding adds a second literal \"Code-Review\" segment name in package loomcli, beside the loomSegmentPerches key at internal/loomcli/wiring.go:1548, against PATTERN-code-conventions: a name that can go stale is one named constant, never a repeated literal."
    fix: "In internal/loomcli/wiring.go, beside `const planReviewSegment = \"Plan-Review\"` (line 1499), declare `// codeReviewSegment is the review segment of the Code-Review perch.` and `const codeReviewSegment = \"Code-Review\"` (package loomcli has no identifier of that name; the loomrecipe one is unexported and in another package). Replace the map key `\"Code-Review\": loomengine.PerchCode` in loomSegmentPerches (wiring.go:1548) with `codeReviewSegment: loomengine.PerchCode`, and replace `c.env.Segments[\"Code-Review\"]` in wireLanding (internal/loomcli/sharedbootstrap.go:501) with `c.env.Segments[codeReviewSegment]`. In internal/loomcli/riskbudget_integration_test.go, TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget, `c.env.Segments[\"Code-Review\"]` may stay a literal, since the test pins the name."
  - id: F17
    severity: BLOCKING
    class: consistency
    location: internal/loomcli/riskbudget.go:56
    summary: "Two new messages in riskbudget.go spell config keys as Go literals, against PATTERN-config-key-names (a key named in a message is rendered in Go by configengine's key-name helper from named constants): the Warn at :56 writes \"gate.risk\", and the hard-cap way forward at :97 writes \"loom.code.hard_max_bounces\"."
    fix: "In internal/gateslot/keynames.go, inside the risk const block, add `// RiskKey is the gate.yaml mapping that holds the path risk ranking.` and `RiskKey = \"risk\"`, and add `// RiskKeyName returns the full name of the gate.yaml mapping that holds the path risk ranking.` with `func RiskKeyName() string { return keyName(RiskKey) }`. In internal/loomcli/riskbudget.go:56 build the Warn text as `\"loom: could not read the task's change to rank it under \"+gateslot.RiskKeyName()+\"; the run keeps its own Code-Review budget\"`. At riskbudget.go:97 replace the literal `loom.code.hard_max_bounces` in the format string with a `%s` fed by `loomengine.FullKeyName(reviewbudget.HardKey(string(loomengine.PerchCode)))` (both exported; loomcli already imports reviewbudget in circling.go, so add the import to riskbudget.go), keeping the rendered text `lym config profiles --set <name>.<recipe>.loom.code.hard_max_bounces=<n>` that TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget asserts."
  - id: F18
    severity: BLOCKING
    class: design
    location: internal/loomcli/riskbudget_integration_test.go#TestWithRiskBudget_FollowsTheTaskChange
    summary: "Two new loom refusals in withRiskBudget have no test that reaches them and asserts their message, against PATTERN-refusal-way-forward: the invalid-budget refusal built by invalid() at internal/loomcli/riskbudget.go:85 and :91 (\"config key profiles.<name>.<recipe>.loom.code...; way forward: fix it with lym config profiles\"), and the former-recipe-name refusal wrapped at :73 (\"config key gate.risk.<level>_profile: run profile ... the recipe's former name; way forward: rename the block\")."
    fix: "In internal/loomcli/riskbudget_integration_test.go, TestWithRiskBudget_FollowsTheTaskChange, after the `odd` hard-cap check and before the origin rewrite (the pair then holds the core/c.go commit, so the change ranks high), add two checks. First: `writeConfigFile(t, configengine.ConfigFile(hub.BoardDir(), \"profiles\"), \"bad:\\n  darn:\\n    loom: {code: {max_bounces: -1}}\\n\")`, a gate copy of riskTestGate with Risk.HighProfile \"bad\", and assert withRiskBudget(location, shedrun.RecipeDarn, ...) returns an error holding \"profiles.bad.darn.loom.code.max_bounces\" and \"lym config profiles\". Second: write profiles.yaml as `\"old:\\n  loom:\\n    loom: {code: {max_bounces: 1}}\\n\"` (\"loom\" is the tapestry recipe's former name in runprofile's recipeRenames), set Risk.HighProfile \"old\", call withRiskBudget(location, shedrun.RecipeTapestry, ...) and assert an error holding \"gate.risk.high_profile\" and \"rename the block\". Each later writeConfigFile replaces the file whole; unverified that writeConfigFile overwrites rather than appends, read internal/loomcli/autonomy_integration_test.go:23 first."
  - id: F19
    severity: MEDIUM
    class: design
    location: internal/gatecli/scope.go:317
    carries: F5
    summary: "A low-risk change still changes no gate scope: a --gate key of scope diff that runs before Finalize keeps running the dependents, while the board entry says a change confined to low-risk paths takes the changed packages alone. The parent ruled this in scope."
    fix: "In internal/gatecli/scope.go computeScope, make a --gate key of scope diff run as scope own when cfg.RiskOf over the change ranks gateslot.RiskLow: read the change as highRiskChange does (parentMergeBase, then impactset.ChangedPaths over root), and when the level is RiskLow set derive = impactset.DeriveChangedTargets and print a stderr line naming the low-paths key, rendered through a new exported gateslot helper over RiskLowPathsKey beside RiskHighPathsKeyName. Leave scope all and scope own keys as they are. Add a row to TestGateTest_Scopes in internal/gatecli/scopes_integration_test.go: a gate key of scope diff, risk.low_paths [\"lib/*\"], an edit to lib/lib.go, asserting f.wantArgs(t, g, []string{\"./lib\"}, guardInvocation) and the stderr line. Update the scope paragraph in internal/gatecli/doc.go, the risk comment in internal/gateslot/template.yaml and the gate.risk lines in docs/overview.md. Unverified: whether any gate key the darn or tapestry recipes call before Finalize has scope diff today; read the gate keys in internal/gateslot/template.yaml first."
  - id: F20
    severity: MEDIUM
    class: decision
    location: internal/loomengine/caps.go#ApplyCodeBudget
    carries: F6
    summary: "The rank takes only loom.code.max_bounces and loom.code.hard_max_bounces from the named profile and drops the block's reviewer models, fans and other modules' keys, while the board entry says the changed paths pick the run's review profile. The parent holds this finding and the record has no added entry settling it."
    fix: "Two choices for the run's parent. Accept the gap: the budget alone sets review depth, as the change description's Design decisions say. Or build it: widen ApplyCodeBudget, renamed to match, to lay every loom.code key of the profile's block over cfg, with TestApplyCodeBudget rows for reviewer_model and reviewer_fan, and update the gate.risk comment in internal/gateslot/template.yaml and the Risk budget section of internal/loomcli/doc.go."
prior:
  - id: F1
    status: resolved
    answer: codeBudgetZero now lays the overlay through withHubRiskBudget, and TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget reaches it over a Markdown-only commit.
  - id: F2
    status: resolved
    answer: perchHardCap takes the seed's recipe and lays the overlay for the Code perch, and the way forward raises the cap in the profile that sets it; the fixer's route is sound, since raising loom.yaml cannot move a cap the profile wins on.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
    answer: Ruled in scope by the parent and the code still keeps scope diff keys unchanged on a low-risk change; carried as F19 with class design.
  - id: F6
    status: open
    answer: Held by the parent, and no added entry in the record settles it; carried as F20.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
    answer: The loop runs each step as its own child process (runChild in internal/shedverbs/loop.go starts the executable with the step argv), and each child arms through armAt, which calls wire, so the reworded docs hold.
---

### [BLOCKING] A second literal of the Code-Review segment name

**Location:** `internal/loomcli/sharedbootstrap.go:501`

**Issue:** `wireLanding` reads `c.env.Segments["Code-Review"]`, a second literal of the segment name that `loomSegmentPerches` already spells at `internal/loomcli/wiring.go:1548`.
PATTERN-code-conventions asks for one named constant referenced everywhere and says a change touching such a literal never adds another.
A rename of the segment would update one site and leave the landing override reading a key that never exists, so the override would silently stop firing.

### [BLOCKING] Config key names written as Go literals in riskbudget.go

**Location:** `internal/loomcli/riskbudget.go:56`

**Issue:** The Warn at :56 names `gate.risk` as a literal, and the hard-cap way forward at :97 names `loom.code.hard_max_bounces` as a literal inside its format string.
PATTERN-config-key-names requires a key named in a message to be rendered in Go by configengine's key-name helper from named constants.
The gatecli side of the same change does this through `gateslot.RiskHighPathsKeyName()`, and the profile block path at :80 goes through `configengine.KeyName`, so these two lines break the file's own convention as well as the rule.

### [BLOCKING] Two new loom refusals reached by no test

**Location:** `internal/loomcli/riskbudget_integration_test.go#TestWithRiskBudget_FollowsTheTaskChange`

**Issue:** PATTERN-refusal-way-forward asks each new refusal in a loom package to land with a test that reaches it and asserts its message.
The unknown-profile and hard-below-soft refusals have one.
The invalid-budget refusal built by `invalid()` has none: `TestApplyCodeBudget` reaches only loomengine's bare error, which carries no way forward and no `profiles.<name>.<recipe>` prefix.
The former-name refusal wrapped with `config key %q:` has none either; runprofile's `TestFormerRecipeNameRefusal` reaches `Settings`, not this wrapping, which names the gate key.
`runprofile.Load` validates no value under a block, so a negative `max_bounces` in profiles.yaml reaches `invalid()` through every fully wired loom verb.

### [MEDIUM] A low-risk change still keeps scope diff keys wide

**Location:** `internal/gatecli/scope.go:317`

**Issue:** Carried from F5, which the parent ruled in scope.
The diff narrows nothing for a low-risk change: only a high-risk change alters a scope, by widening scope `own`.
The board entry asks that a change confined to low-risk paths take the changed packages alone.

### [MEDIUM] The rank picks only the Code-Review budget, not the review profile

**Location:** `internal/loomengine/caps.go#ApplyCodeBudget`

**Issue:** Carried from F6, held by the parent.
The decision record has no `Added after Discussion` entry, so the hold stands and the finding stays with the parent.

## Focus notes

- Path form reaching `RiskOf`: settled, not a defect.
  `withRiskBudget` takes `ChangedPathsBothSides`, which runs `git diff --name-only -z` in the fabric's warp path, and git prints those names relative to the repository top whatever the working directory.
  `highRiskChange` takes `impactset.ChangedPaths` over `root`, which `buildRoot` sets to `location.WorktreePath()`, the worktree top, not the anchor; a `checkoutRoot` replaces it only with another checkout's top.
  Its `git ls-files --others` output is relative to that directory, so it is also top-relative.
  A hub whose anchor sits in a subdirectory changes neither root, so both readers hand `RiskOf` worktree-relative slash paths, as `inert_paths` matching already assumes.
- Re-wiring between rounds: settled, the reworded claim holds.
  `runChild` in `internal/shedverbs/loop.go` starts every step as its own `lym loom step` child process, and the child arms through `armAt`, which calls `wire` on the full path.
  So a commit made by one step is ranked by the wiring of the next step.
- One budget for every reader: settled for the readers the docs name.
  `wire`, `codeBudgetZero` and `perchHardCap` all lay the overlay from the same `gateslot.LoadConfig(fabricengine.ConfigDirs(location))`.
  `wire`'s extra `withTapestry` and `ApplyAutonomy` touch no `code` key, so the three give one value.
  One further reader misses the overlay: `loomReviewBudget` in `internal/loomcli/arm.go` reloads loom.yaml without it on the lightweight wiring, so `lym loom status` reports the run's own Code-Review budget, not the one a risk profile makes the engine enforce.
  The change description already says other readers were not checked.
  This round raises new findings only at BLOCKING on changed hunks, and `arm.go` is no changed file, so it is recorded here and not filed.
