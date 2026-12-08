---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/gatecli/scope.go#narrowTiersByDir
    summary: A diff_only tier whose narrowed share selects no test runs whole when it lacks shared_build, so a slow tier runs at landing for exactly the change that reaches none of its test classes
    fix: "In narrowTiersByDir (internal/gatecli/scope.go), after assignShare, give each tier of group.tiers whose share has noTests set and whose tier (cfg.Tier) does not set SharedBuild the empty share tierScope{} in place of the noTests share. scopeInvocations (internal/gatecli/tiers.go:320-345) then plans no invocation for it, as the go branch does for an empty DiffOnlyShare. Leave the computed, --base and --card forms (diffScopeByDir, dotnetScope, importScope) on their current rule. Update the narrowTiersByDir doc comment, the gate.tiers.<tier>.diff_only line of internal/gateslot/template.yaml:18, the dotnet paragraph of internal/gatecli/doc.go, and the third Design decisions bullet of _lym/landing/summary.md to say that a diff_only narrowing whose share selects no test runs that tier not at all. Add one assertion to the dotnet step of TestGateTest_ScopeFlows (internal/gatecli/scopes_integration_test.go): after an edit to a .cs file no test class names (the existing cs/Lib/Unused.cs edit of the shared_build step fits), a --gate finalize call with tier1 diff_only runs no tier1 invocation. Unverified: that the stand-in fixture's tier1 has no shared_build in the writeDotnet config without scopesSharedBuild."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/scope.go#narrowTiersByDir
    summary: The entry asks that a change to shared types still run every landing tier whole, but no code detects a shared type; a widely used type narrows to the classes that spell its name, and the diff's own doc says the narrowed landing no longer catches the references that never do
    fix: "This needs the parent to choose, since the entry names no test for what makes a type shared. (a) Build the rule: in narrowTiersByDir, keep the tiers of a group whole, printing the reason through assignShare's fallback line, when the derived dotnet share selects classes in more than one test project. A concrete cut for this is len(derived.share.modules) > 1 for a dotnet share; the python and typescript shares hold one module and need a cut of their own, such as more than one selected test file outside the changed file's own directory. Then name the rule in the narrowTiersByDir doc, in template.yaml:18 and in the summary's first Design decisions bullet. (b) Accept the gap: the parent records that a shared-type change narrows like any other, and the summary keeps its first Design decisions bullet. Unverified: whether a project-count cut matches what the operator means by a shared type."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/keynames.go:16
    summary: The diff declares tierDiffOnlyLeaf, gatesKey and scoperKey in gateslot a second time beside internal/gatecli/keynames.go's own constants of the same names and values, against PATTERN-code-conventions' one-named-constant rule
    fix: "In internal/gateslot/keynames.go, export the three as TierDiffOnlyLeaf = \"diff_only\", GatesKey = \"gates\" and ScoperKey = \"scoper\", each with a doc comment, and use them in internal/gateslot/reinterpret.go's FlagDiffOnlyNarrowing. In internal/gatecli/keynames.go, set scoperKey = gateslot.ScoperKey, gatesKey = gateslot.GatesKey and tierDiffOnlyLeaf = gateslot.TierDiffOnlyLeaf, the way the block already takes busyQuitSecKey from gaterun, adding the gateslot import (gatecli already imports gateslot elsewhere, so no cycle arises). In gateslot, replace the \"gates\" literals at internal/gateslot/reinterpret.go:41 and :113 and internal/gateslot/config.go:762 with GatesKey, and keyName(\"scoper\") at internal/gateslot/config.go:468 with keyName(ScoperKey)."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/scope.go#diffOnlyRisk
    summary: The low-risk move narrows every --gate key of scope all, webster, adopt and parent-align included, while the entry asks only for the landing gate to scale
    fix: "In diffOnlyRisk (internal/gatecli/scope.go), set risk.Low only when request.gate == gateslot.FinalizeGateKey, leaving risk.High on every key so a high-risk change still keeps any diff_only tier whole. Narrow the prose to match: the narrowDiffOnlyTiers doc comment, internal/gatecli/doc.go:47 and :52, internal/gateslot/template.yaml:68 (\"On a gate key of scope all, such as finalize\" becomes the finalize key alone), the low_paths line of FlagDiffOnlyNarrowing in internal/gateslot/reinterpret.go, and the second Design decisions bullet of _lym/landing/summary.md. Add a TestDiffOnlyTiers row only if the gating moves into gatecore. Otherwise extend the integration step's low-risk call with one --gate webster call that runs tier0 over ./...; this is unverified, because the dotnet fixture may not list webster with scope all."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize.go#changeTrustsNarrowing
    summary: A high-risk change still gets Finalize's --diff call, which narrows every tier through the computed scope, and its --tier0-base call, which narrows tier0 under go; the entry asks that a high-risk change run every landing tier whole
    fix: "Make changeTrustsNarrowing (internal/landingshed/finalize.go:1297) return false when the landed change ranks high under gate.risk, logging at Info that the gate runs its call as it is because the change touches a gate.risk.high_paths path. The ranking can go through the GateNarrowingTrusted dependency it already calls with the landed paths: have that dependency's gate-side implementation return false when gateslot.Config.RiskOf(paths) == gateslot.RiskHigh. Unverified: where GateNarrowingTrusted is wired, which this review did not read, so the fixer must find its implementation. Then drop the fourth Design decisions bullet of _lym/landing/summary.md and state the rule in internal/landingshed/doc.go beside the --tier0-base paragraph."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/dotnetscope.go#dotnetShare
    summary: A narrowed .NET diff_only tier whose selected classes are none of its own still builds and starts the test host, with the class terms ANDed with its filter and no test discovered, so the slow tier still runs a build at landing for a change that reaches none of its classes
    fix: "This needs the parent to choose. (a) Build it: lym would need to know which test classes each tier's filter selects before the run, which no code reads today, then drop a tier whose filter excludes every selected class. (b) Accept the bound as the summary's fifth Design decisions bullet states it. Unverified: whether a vstest run that discovers no test passes the vstest counter or fails the tier. This review did not read the vstest counter's zero-test path, and a failure there would turn this into a landing that always fails."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:27
    summary: Three texts still describe a key of scope all as running whole bar --diff, --tier0-base and diff_only, leaving out the low-risk and high-risk moves the diff adds
    fix: "In internal/gateslot/template.yaml:27, change finalize and adopt's \"(scope all, the whole tree, or no tier once gate.inert_paths is set …)\" to add that a diff_only tier, and every tier on a change inside gate.risk.low_paths, runs over the diff from the merge base. In internal/gatecli/cli.go:91, change \"all runs every tier whole bar --diff, --tier0-base and \" + tierKeyName(...) to also name the low-risk move, rendering gate.risk.low_paths through gateslot.RiskLowPathsKeyName(). In internal/gatecli/scope.go:235, change \"the tiers that set gate.tiers.<tier>.diff_only\" to \"the tiers that set gate.tiers.<tier>.diff_only or that gate.risk moves\". Each text must follow F4's outcome on which keys the low-risk move reaches."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go#FlagDiffOnlyNarrowing
    summary: FlagDiffOnlyNarrowing flags gate.risk.low_paths on a hub under the none scoper, and gate.risk.high_paths on a hub with no diff_only tier, though neither hub's landing moves
    fix: "In FlagDiffOnlyNarrowing, read the scoper and its langtable row before the risk checks, and flag neither risk key when the scoper is absent, unknown or of scope kind langtable.ScopeWhole. Flag gate.risk.high_paths only when some tier in the file sets diff_only: true, decoded the way the existing tier loop decodes it. Add TestFlagDiffOnlyNarrowing rows: low_paths under scoper none, unflagged; high_paths under scoper dotnet with no diff_only tier, unflagged. Unverified: whether the existing rows LowPathsAreFlagged and HighPathsAreFlagged, which set no scoper, must gain a scoper and a diff_only tier to stay flagged."
---

### [BLOCKING] A diff_only tier whose share selects no test runs whole

**Location:** `internal/gatecli/scope.go#narrowTiersByDir`

**Issue:** The entry's Expected says "A slow tier runs at landing only when the closure reaches one of its test classes."
`narrowTiersByDir` hands a `noTests` share through `assignShare` unchanged, and the run planning keeps its rule for such a share: a tier without `shared_build` runs whole (`internal/gatecli/tiers.go:178-180`, `:334-335`).
A one-file change that no test class names, such as the help string in the entry's Seen, therefore runs the slow tier1 whole, the outcome the entry exists to remove.
Under the go scoper the same diff_only narrowing gives an empty share and runs nothing.
The summary's third Design decisions bullet keeps the rule on purpose, but the entry rules it out for the landing tiers.

### [BLOCKING] Shared-type changes narrow instead of running every landing tier whole

**Location:** `internal/gatecli/scope.go#narrowTiersByDir`

**Issue:** The entry's Expected says "a change that touches project files, shared types or high-risk paths still runs every landing tier whole."
Project files fall back to whole through `dotnetimpact.DeriveDiff` (`internal/dotnetimpact/derive.go:51-52`), and high-risk paths go through `DiffOnlyTiers`.
Nothing detects a shared type, though.
The summary's first Design decisions bullet reads a small closure as "a derivation that does not fall back" and says a widely used type "selects many classes rather than falling back".
The diff's own edit to `internal/gatecli/doc.go:228` records the cost: the class closure misses references that never spell the changed type's name, and a landing a diff_only tier or a low-risk change narrows no longer catches them.
The entry gives no test for what makes a type shared, so the rule is the parent's choice.

### [BLOCKING] gateslot declares the gate key-name constants a second time

**Location:** `internal/gateslot/keynames.go:16`

**Issue:** `tierDiffOnlyLeaf`, `gatesKey` and `scoperKey` are new in `internal/gateslot/keynames.go:16-23` with the values `internal/gatecli/keynames.go:19,20,28` already declares.
gateslot also keeps its own `"gates"` and `"scoper"` literals (`reinterpret.go:41,113`, `config.go:468,762`) beside the new constants.
PATTERN-code-conventions, Named constants: "one named constant, declared once and referenced everywhere, never a repeated literal."

### [MEDIUM] The low-risk move reaches every key of scope all

**Location:** `internal/gatecli/scope.go#diffOnlyRisk`

**Issue:** `DiffOnlyTiers` narrows every narrowable tier of any `--gate` key of scope all on a low-risk change: `webster`, `adopt` and `parent-align` as well as `finalize` (`internal/gateslot/template.yaml:41-44`).
The entry asks for the landing gate to scale.
The summary's second Design decisions bullet widens this to every key with no added entry behind it.

### [MEDIUM] Finalize's own narrowing ignores a high-risk ranking

**Location:** `internal/landingshed/finalize.go#changeTrustsNarrowing`

**Issue:** `diffOnlyRisk` is read only on the `--all` path through `narrowDiffOnlyTiers`.
Finalize's `--diff` call (`finalize.go:1252`) turns a key of scope all into the computed form (`internal/gatecli/scope.go:120-131`), which narrows every tier with no risk check.
Its `--tier0-base` call (`finalize.go:1256`) narrows tier0 under go.
`changeTrustsNarrowing` (`finalize.go:1297-1324`) never consults `gate.risk`.
The summary states the gap in its fourth Design decisions bullet, but the entry asks that a high-risk change run every landing tier whole.

### [MEDIUM] A .NET diff_only tier builds and discovers no test when none of its classes are selected

**Location:** `internal/gatecli/dotnetscope.go#dotnetShare`

**Issue:** The selected class terms go to every tier of the directory, ANDed with each tier's own `filter`.
A tier whose filter excludes every selected class still runs its build and test host, and discovers no test, as the summary's fifth Design decisions bullet admits.
That falls short of "a slow tier runs at landing only when the closure reaches one of its test classes".
Closing it needs per-tier class knowledge that lym does not hold, so the choice is the parent's.

### [LOW] Three texts still describe scope all without the risk moves

**Location:** `internal/gateslot/template.yaml:27`

**Issue:** These texts still describe a key of scope all as running whole bar `--diff`, `--tier0-base` and `diff_only`:
- `template.yaml:27`, the finalize and adopt description;
- `internal/gatecli/cli.go:91`, the `lym gate test` help;
- `internal/gatecli/scope.go:235`, the `computeScope` doc.

None of them names the low-risk move that now narrows every tier, or the high-risk keep.

### [LOW] The reinterpretation flags risk keys whose behaviour did not change

**Location:** `internal/gateslot/reinterpret.go#FlagDiffOnlyNarrowing`

**Issue:** Two risk keys are flagged on hubs whose landing does not move:
- `gate.risk.low_paths` is flagged on every hub, but under the `none` scoper `NarrowableTiers` gets `scoperNarrows` false and nothing moves.
- `gate.risk.high_paths` is flagged on every hub, but without a `diff_only` tier the high branch of `DiffOnlyTiers` moves nothing (`internal/gatecore/scope.go:345-349`).

PATTERN-config-layers asks a reinterpretation to flag the values whose meaning changed.
These lines tell a hub about a change it does not get.

## Rejected

- Default config does not narrow (focus 1): with no `diff_only` tier and no `gate.risk.low_paths`, a dotnet hub's `finalize` still runs whole. The fix is a one-time per-tier opt-in, not the per-run narrowing the entry's Workaround rejects, so it is not a scope gap.
- Test economy: the code-tests lens found every critical behaviour pinned by a row or a step inside an existing broad test, and no redundant or tautological test. I agree.
- `sc.whole` left true beside `sc.tiers` in `narrowTiersByDir`: every reader goes through `forTier`, so the shares win.
- `diffOnlyRisk` on an unreadable change: it ranks at neither level and the diff_only tiers narrow as before the change. The derivation then reads the same base and falls back or fails on its own, so a high-risk change cannot narrow silently through this path.

## Focus departures

- "trace `assignShare` … settle whether the tier still runs, runs whole, or fails on zero discovered tests, per scoper (dotnet, python, typescript)": settled for the run planning (F1, F6). I did not read the vstest counter's zero-discovery path, so whether a .NET run that discovers no test passes is left unverified in F6. pytest's no-tests exit is handled by its counter (`internal/gatecli/junitcounter.go:26`), and vitest gets `--passWithNoTests` on a narrowed share (`template.yaml` vitest line).
