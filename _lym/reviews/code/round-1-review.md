---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/landingdeps.go#codeBudgetZero
    summary: "codeBudgetZero reads the Code-Review budget without the risk overlay, so Parent-Align's over-cap check on the fixer change is skipped when a low-risk profile turns Code-Review off."
    fix: "In internal/loomcli/landingdeps.go codeBudgetZero, after loomengine.LoadConfig succeeds, lay the same risk budget wire lays: load gateCfg with gateslot.LoadConfig(fabricengine.ConfigDirs(l)), keep the zero gateslot.Config when errors.Is(err, gateslot.ErrConfigAbsent) and return any other error, then set cfg, err = withRiskBudget(l, recipe, gateCfg, cfg) and return its error, before the cfg.Caps(loomengine.PerchCode).Soft == 0 check. withRiskBudget and recipe are both in scope there (package loomcli, recipe is the function's parameter). Add a row to the test that covers codeBudgetZero, or a new tier1 test beside TestWithRiskBudget_FollowsTheTaskChange, where gate.risk.low_profile names speed and a Markdown-only commit makes codeBudgetZero report true for a darn run whose layered loom.code.max_bounces is above 0."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/circling.go#perchHardCap
    summary: "perchHardCap resolves the Code-Review hard cap from loom.yaml without the risk overlay, so lym loom circling enforces and names a hard cap other than the one the run's Code-Review segment uses."
    fix: "In internal/loomcli/circling.go perchHardCap, when perch is loomengine.PerchCode, lay the risk budget over cfg before cfg.Caps(perch): load gateCfg as in F1 and call withRiskBudget(location, recipe, gateCfg, cfg). Unverified: how perchHardCap gets the run's recipe; it takes only location and row. The fixer must find the recipe source the circling preRun has (for example the run's seed read through shedrun for shedrun.SelfRunID) and pass the recipe in. When the overlay supplies the hard cap, the raise route still names loom.code.hard_max_bounces; extend that message to say the run's gate.risk profile sets the value, naming gateslot.RiskProfileKeyName(level)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/riskbudget.go:67
    summary: "withRiskBudget ranks the change from fabricengine.ChangedPaths, which uses git diff --name-only with default rename detection and no -z, so a file moved out of a high-risk path ranks by its new path alone and a non-ASCII path arrives C-quoted and matches no pattern."
    fix: "In internal/loomcli/riskbudget.go withRiskBudget, replace handle.ChangedPaths(base, \"HEAD\") with handle.ChangedPathsBothSides(base, \"HEAD\") (internal/fabricengine/parenttips.go:99), which lists both sides of a rename and reads NUL-separated output. Add a step to TestWithRiskBudget_FollowsTheTaskChange, or a sibling test over its own pair, that commits core/c.go, then a commit moving it to moved.md on a fresh pair whose base already holds core/c.go, and asserts the high-risk profile's budget."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/riskbudget.go:59
    summary: "A failure to read the task base, open the fabric or list the changed paths fails every fully wired loom verb, resume and run included, with no way forward, where highRiskChange degrades the same failure to a logged warning."
    fix: "In internal/loomcli/riskbudget.go withRiskBudget, on an error from recordedTaskBase, fabricengine.Open or handle.ChangedPaths, log logger.Warn(\"loom: could not read the task's change to rank it under gate.risk; the run keeps its own Code-Review budget\", \"cause\", err) and return cfg, nil. Keep the unknown-profile error as it is. Update the withRiskBudget doc comment and the loomcli doc.go Risk budget paragraph to say a change that cannot be read keeps the run's budget."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/scope.go:317
    summary: "A low-risk change changes no gate scope: keys of scope diff or all that run before Finalize still run the dependents or the whole tree, while the board entry says a change confined to low-risk paths takes the changed packages alone."
    fix: "Two choices for the run's parent. Accept the gap: keep the code, and the change description's Design decisions bullet stays the reading (scope own keys are already the changed packages alone). Or build it: in computeScope, make a --gate key of scope diff run as scope own when cfg.RiskOf over the change ranks RiskLow, with a stderr line naming gate.risk.low_paths, a row in TestGateTest_Scopes for it, and the gatecli doc.go and docs/overview.md lines updated."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomengine/caps.go#ApplyCodeBudget
    summary: "The rank takes only loom.code.max_bounces and loom.code.hard_max_bounces from the named profile, dropping its reviewer_model, reviewer_fan and other modules' keys, while the board entry says the changed paths pick the run's review profile."
    fix: "Two choices for the run's parent. Accept the gap: the budget alone sets review depth, as the change description's Design decisions say. Or build it: widen ApplyCodeBudget (and rename it to match) to lay every loom.code key of the profile's block over cfg, with a TestApplyCodeBudget row for reviewer_model and reviewer_fan, and update the template.yaml risk comment and the loomcli doc.go Risk budget paragraph."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go:685
    summary: "No test drives wire with gate.risk set, so dropping the withRiskBudget call, or moving it after loomSegmentSettings reads loomCfg, fails nothing."
    fix: "Add a tier1 test in internal/loomcli that arms a darn run on a hubforge pair whose hub gate.yaml sets risk.high_paths [core/*] and risk.high_profile wide, commits core/c.go, runs the full wiring (through armAt or wire on a loomCLI for that pair), and asserts the Code-Review entry of c.shedPaths.MaxBounces, or the Code-Review segment settings, is 3 with hard cap 4. Unverified: which existing loomcli test helper arms a full wiring on a hubforge pair; the fixer must find one."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:1155
    summary: "No row covers a hub with gate.risk.high_paths set whose change touches no high-risk path, so removing the RiskOf check in highRiskChange would widen every scope own call and no test would fail."
    fix: "Add a row beside the high-risk row in TestGateTest_Scopes: the same config with risk.high_paths [core/*], the same edit to lib/lib.go, asserting f.wantArgs(t, g, []string{\"./lib\"}, guardInvocation) and that stdout does not hold the widening line."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/riskbudget.go:82
    summary: "The unknown-profile refusal wraps runprofile.Lookup's message, whose way forward tells the agent to fix the task's profile field, which cannot clear a bad gate.risk profile name."
    fix: "In withRiskBudget, replace the profiles.Lookup call with a lookup in profiles.ByName[name], and on a miss return fmt.Errorf(\"config key %q names unknown run profile %q (known: %s); way forward: name a known profile in it, or set it to \\\"\\\", with \\\"lym config gate\\\" from the hub's prime worktree\", gateslot.RiskProfileKeyName(level), name, strings.Join(profiles.Names(), \", \")). The existing assertion in TestWithRiskBudget_FollowsTheTaskChange still holds."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/caps.go#ApplyCodeBudget
    summary: "Profile budget values are laid over after LoadConfig's reviewbudget check, so a negative cap is applied and a non-integer value is dropped with no log."
    fix: "In ApplyCodeBudget, return (Config, error): refuse a negative max_bounces or hard_max_bounces, and a held key whose value is neither nil nor an int, with an error naming the profiles key, configengine.KeyName(runprofile module name, <profile>.<recipe>.loom.code.<leaf>) built by the caller, and a way forward to fix it with lym config profiles. Have withRiskBudget wrap the error with the profile name and recipe. Add TestApplyCodeBudget rows for -1 and \"3\"."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/riskbudget.go:84
    summary: "A profile that holds the recipe's block under its former name is read as holding no block and silently keeps the run's budget, where Profiles.Settings refuses that case with the hand-rename way forward."
    fix: "In internal/runprofile/runprofile.go add an exported method (p Profiles) Block(name, recipe string) (map[string]any, bool, error) that returns the block and true when held, false with no error when absent, and the former-name refusal Settings builds when heldFormerName finds one. Call it from withRiskBudget in place of profile[recipe]."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/config_test.go:137
    summary: "No test decodes risk.low_paths, risk.high_profile or risk.low_profile from a gate.yaml document, and no test covers the degrade paths of highRiskChange (no parent branch, unreadable diff) or withRiskBudget (standalone run)."
    fix: "Add a gateslot config decode test row that loads a gate.yaml holding a risk mapping with all four keys and asserts Config.Risk equals the literal RiskConfig. Add a TestWithRiskBudget step, or a sibling test, on a worktree with no recorded parent branch asserting the layered budget comes back unchanged."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The change description says an unknown gate.risk profile fails every loom wiring including the status and pause verbs, but status and pause take the lightweight wiring, which never calls withRiskBudget."
    fix: "In _lym/landing/summary.md, To check by hand, first bullet: replace \"including the status and pause verbs\" with \"every verb on the full wiring, such as run and resume; status and pause take the lightweight wiring and are not blocked\"."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names gate, but the change also sets every loom run's Code-Review budget and can fail every fully wired loom verb."
    fix: "In _lym/landing/summary.md, Merge danger section, change the line to \"**Blast radius:** hub\"."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/doc.go
    summary: "The Risk budget paragraph, runprofile doc and change description say a commit made during the run sets the budget of the rounds that follow, but the level is read only when a process wires, and the shed driver loops in one process."
    fix: "site not found — unverified whether the shed driver (internal/sheddriver/drive.go) runs wire again between Code-Review rounds; the fixer must find out. If it does not, reword internal/loomcli/doc.go's line to \"The level is read each time a loom verb wires, so a run started or resumed after a commit that touches a high-risk path takes the higher budget\", make the same change in internal/runprofile/doc.go, the withRiskBudget doc comment and the change description's Design decisions bullet. If it does, name in the doc the point where the driver re-wires."
---

### [BLOCKING] Parent-Align reads the Code-Review budget without the risk overlay

**Location:** `internal/loomcli/landingdeps.go#codeBudgetZero`

**Issue:** `codeBudgetZero` loads `loom.yaml` afresh (`landingdeps.go:730-734`) and never lays the risk profile's budget over it.
`ParentAlign.judgeFixerChange` (`internal/landingshed/parentalign.go:434-443`) skips the over-cap check on the fixer change when the review reads as not off.
When `gate.risk.low_profile` names `speed`, the template darn block sets `loom.code.max_bounces: 0` (`internal/runprofile/template.yaml:36`).
The engine then runs no Code-Review round, while Parent-Align still sees the layered soft cap above 0.
The fixer's change is then neither reviewed nor checked against the caps, which hollows a landing guard.
The reverse case, a high-risk profile raising a layered 0, makes Parent-Align enforce caps a following review would have covered.

### [MEDIUM] Circling uses a hard cap other than the run's

**Location:** `internal/loomcli/circling.go#perchHardCap`

**Issue:** `perchHardCap` loads `loom.yaml` and calls `cfg.Caps(perch)` (`circling.go:364-375`) behind the circling `hardCap` seam (`circling.go:313-315`).
Under a `wide` high-risk profile the darn run's Code-Review hard cap is 4, while circling enforces and reports the layered value.

### [MEDIUM] A move out of a high-risk path does not rank high for the budget

**Location:** `internal/loomcli/riskbudget.go:67`

**Issue:** `fabricengine.ChangedPaths` runs `git diff --name-only from to` (`internal/fabricengine/configchanges.go:122`) with git's default rename detection and line-separated, quoted output.
The fork confirmed in a throwaway repository that a `git mv core/c.txt c.txt` lists `c.txt` alone.
The gate side's `impactset.ChangedPaths` lists both sides of a rename (`internal/impactset/derive.go:40`), so the two consumers rank the same change differently.

### [MEDIUM] A git read failure blocks every fully wired loom verb

**Location:** `internal/loomcli/riskbudget.go:59`

**Issue:** `withRiskBudget` returns the error from `recordedTaskBase`, `fabricengine.Open` or `ChangedPaths` as is, and `wire` (`wiring.go:685-687`) fails with it.
Resume, run and the row verbs are then refused, with no `way forward:` clause.
`highRiskChange` meets the same failure by logging at Warn and keeping the default.
Under `PATTERN-refusal-way-forward`, a guard that does not protect correctness warns rather than halts, and the run's own budget is a sound fallback.

### [MEDIUM] A low-risk change leaves every gate scope as it was

**Location:** `internal/gatecli/scope.go:317`

**Issue:** The board entry says a change confined to low-risk paths takes "the changed packages alone".
gatecli never reads `RiskLow`, so keys of scope `diff` or `all` that run before Finalize keep their wider scope.
Only the change description's Design decisions limit the goal to scope-`own` keys, and the record holds no added entry for that reading, so the choice is the parent's.

### [MEDIUM] The rank takes the profile's bounce budget alone

**Location:** `internal/loomengine/caps.go#ApplyCodeBudget`

**Issue:** The board entry says the changed paths pick the run's review profile.
`ApplyCodeBudget` copies only `code.max_bounces` and `code.hard_max_bounces`.
The profile's `reviewer_model`, `reviewer_fan` and its other modules' keys, such as `sampler.code_review`, are dropped without notice.
In the template these also set review depth.
The narrowing appears only in the change description, so it is a choice for the parent.

### [MEDIUM] The wiring call has no test

**Location:** `internal/loomcli/wiring.go:685`

**Issue:** `TestWithRiskBudget_FollowsTheTaskChange` calls `withRiskBudget` directly.
Nothing would catch a dropped call in `wire`, or one moved after `loomSegmentSettings` reads `loomCfg`.

### [MEDIUM] No row pins that a non-matching change keeps scope own

**Location:** `internal/gatecli/scopes_integration_test.go:1155`

**Issue:** The existing scope-`own` rows set no `risk` mapping, so they reach only the empty-`HighPaths` return.
A `highRiskChange` that skipped the `RiskOf` check would widen every call on a hub with patterns, and no test would fail.

### [LOW] The unknown-profile refusal points at the task's profile field

**Location:** `internal/loomcli/riskbudget.go:82`

**Issue:** The wrapped `runprofile.Lookup` message ends with a way forward about the task's profile field (`runprofile.go:112`).
That step cannot fix a name `gate.risk` gives.

### [LOW] Profile budget values are never validated

**Location:** `internal/loomengine/caps.go#ApplyCodeBudget`

**Issue:** The overlay runs after `LoadConfig`'s `reviewbudget.CheckResolved` (`internal/loomengine/config.go:1043-1060`).
A negative cap is applied as given, and a string value is dropped with no log.

### [LOW] A block under the recipe's former name is ignored without notice

**Location:** `internal/loomcli/riskbudget.go:84`

**Issue:** `profile[recipe]` misses a block keyed by the recipe's former name.
`Profiles.Settings` refuses that case with a hand-rename way forward (`runprofile.go:146-158`); here the run keeps its budget with only an Info log.

### [LOW] Decode and degrade paths are untested

**Location:** `internal/gateslot/config_test.go:137`

**Issue:** The `risk.low_paths`, `risk.high_profile` and `risk.low_profile` yaml tags are never decoded from a document.
The degrade paths of `highRiskChange` and the standalone return of `withRiskBudget` have no row.

### [LOW] The change description misstates which verbs an unknown profile blocks

**Location:** `_lym/landing/summary.md`

**Issue:** `status` and `pause` are lightweight verbs (`internal/loomcli/cli.go:368`; `arm.go:259-262`), and `wireLightweight` never calls `withRiskBudget`.

### [LOW] The blast radius names less than the change can break

**Location:** `_lym/landing/summary.md`

**Issue:** The change sets every loom run's Code-Review budget.
It can also fail every fully wired loom verb (F4 and an unknown profile), and widen gate scopes.
A wrong change reaches beyond the gate module.

### [LOW] Docs claim the budget follows commits within a run

**Location:** `internal/loomcli/doc.go`

**Issue:** `wire` runs once per process at `armAt` (`internal/loomcli/arm.go:258-265`).
The shed driver's settle loop steps the run inside one process (`internal/sheddriver/drive.go` header).
So the claim that a commit sets the budget of the rounds that follow is unproven, and false if the driver never re-wires.
The test name `FollowsTheTaskChange` calls `withRiskBudget` directly and does not show that the claim holds.

## Rejected

- A green-ancestor base skipping the dependents of a high-risk file: `newestWholeAncestor` takes only whole entries (`internal/gatecli/green.go:260`), so those dependents already ran whole.
- The green fingerprint not carrying `Risk`: the affected-set fork raised no finding and named it unverified, and a fingerprint change keyed on the risk mapping is not needed for correctness, since the widening reads the change on every call.

## Focus departures

- "Do both path lists reach `RiskOf` as worktree-relative slash paths … Check a hub whose anchor or gate `root` is a subdirectory …": the subdirectory-anchor case was not driven. Both readers return repository-root-relative paths for tracked changes, and no fixture with a subdirectory anchor was built this round.
- "Trace when `wire` runs relative to a live run and the Code-Review rounds …": the trace reached `armAt` and the one-process driver loop, but did not confirm whether the driver re-wires between rounds. F15 records the gap as unverified.
- The rubric's reading list names `lym board get`; the call refused without a JSON payload, so the board entry was read from the record's `## Goal`, which carries it.
