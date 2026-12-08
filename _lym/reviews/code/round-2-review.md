---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: narrowTiersByDir now gives a noTests share of a tier without shared_build the empty tierScope{}, which scopeInvocations (internal/gatecli/tiers.go) plans no invocation for, and the dotnet step of TestGateTest_ScopeFlows asserts the Unused.cs edit runs tier0 alone.
  - id: F2
    status: open
    answer: Ruling arbiter-r1-a69d77 chose option (a), but narrowTiersByDir holds no check on the number of selected test projects, the four texts the ruling names do not state the rule, and TestGateTest_ScopeFlows has no two-project assertion.
  - id: F3
    status: resolved
    answer: gateslot exports TierDiffOnlyLeaf, GatesKey and ScoperKey, gatecli's keynames.go takes its constants from them, and the named literals in reinterpret.go and config.go use them.
  - id: F4
    status: resolved
    answer: diffOnlyRisk sets Low only when request.gate is gateslot.FinalizeGateKey, the prose names the finalize key alone, and the integration step pins that a webster call stays whole.
  - id: F5
    status: resolved
    answer: gateNarrowingTrustedLookup (internal/loomcli/roundgate.go) returns false for a change cfg.RiskOf ranks high, and both fillers of GateNarrowingTrusted, landingdeps.go and darnwiring.go, take it, so changeTrustsNarrowing adds neither --diff nor --tier0-base for such a change.
  - id: F6
    status: open
    answer: No added entry settles it; ruling arbiter-r1-6043ca accepts the gap, so the carried finding asks for no code change.
  - id: F7
    status: resolved
    answer: template.yaml's gate.gates line, the lym gate test help and the computeScope doc now name the diff_only and low-risk narrowing of a key of scope all.
  - id: F8
    status: resolved
    answer: The fixer's reason holds, since F5 makes gate.risk.high_paths move Finalize's narrowing with no diff_only tier; both risk keys go unflagged under an absent, unknown or whole-scope scoper, and TestFlagDiffOnlyNarrowing pins the none-scoper row.
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: internal/gatecli/scope.go#narrowTiersByDir
    summary: Ruling arbiter-r1-a69d77 asks that a dotnet diff_only or low-risk share selecting classes in more than one test project keep its tiers whole, but narrowTiersByDir narrows such a share, so a shared-type change still lands over the classes that spell its name alone
    fix: "In narrowTiersByDir (internal/gatecli/scope.go), after kind.diffShare returns, when the hub's scope kind is the dotnet one (scopeKindOf(cfg) holding dotnetDiffShare, or cfg.Language().Gate.Scope == langtable.ScopeDotnetProjects) and len(derived.share.modules) > 1, replace derived with derivedShare{share: tierScope{whole: true}, fallback: <a reason naming the selected test projects and that a change reaching more than one counts as a shared-type change>} before assignShare, so assignShare prints the reason through its fallback line and the tiers stay whole. Leave the python and typescript kinds, the computed, --base and --card forms and Finalize's --diff call on their current rule. State the rule in the narrowTiersByDir doc comment, in the gate.tiers.<tier>.diff_only line of internal/gateslot/template.yaml, in the dotnet paragraph of internal/gatecli/doc.go and in the first Design decisions bullet of _lym/landing/summary.md, which today says a widely used type selects many classes rather than falling back. Add one assertion to the dotnet step of TestGateTest_ScopeFlows (internal/gatecli/scopes_integration_test.go): an edit whose closure selects classes in two test projects runs the diff_only tier1 whole on a --gate finalize call. Unverified: that the writeDotnet fixture holds a second test project with a class naming a type of cs/Lib; if it holds none, the step adds one."
  - id: F2
    carries: F6
    severity: MEDIUM
    class: decision
    location: internal/gatecli/dotnetscope.go#dotnetShare
    summary: A narrowed .NET diff_only tier whose filter excludes every selected class still builds, then discovers no test and passes, so a landing pays that tier's build for a change that reaches none of its classes
    fix: "Two choices. (a) Accept the gap: ruling arbiter-r1-6043ca already accepts it as the fifth Design decisions bullet of _lym/landing/summary.md states it, with the board note finalize-gate-sc-followup-6043ca for the follow-up, so the target needs no change. (b) Build it: read which test classes each tier's filter selects before the run and drop a tier whose filter excludes every selected class, which no code reads today."
  - id: F3
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/doc.go:91
    summary: Comment lines this round added name the diff_only and shared_build config keys bare, against PATTERN-config-key-names, which asks every comment and doc to name a config key in full
    fix: "Write each key in full as gate.tiers.<tier>.diff_only or gate.tiers.<tier>.shared_build. In internal/gatecli/doc.go, the three added lines of the dotnet and python paragraphs: \"by `diff_only` or a low-risk change\" (twice) and \"or has `shared_build`\". In internal/gatecli/scope.go, the narrowDiffOnlyTiers doc line \"narrows every tier the call runs whole so, diff_only or not\" and the narrowTiersByDir doc line \"bar the shared build of a tier with shared_build\"."
---

### [BLOCKING] The shared-type rule the arbiter ruled is not built

**Location:** `internal/gatecli/scope.go#narrowTiersByDir`

**Issue:** The board entry asks that a change touching shared types still run every landing tier whole, and ruling arbiter-r1-a69d77 settles how: a dotnet `diff_only` or low-risk share whose selected classes span more than one test project keeps its directory group's tiers whole.
`narrowTiersByDir` (internal/gatecli/scope.go:729-755) passes every derived share straight to `assignShare`, which narrows unless the derivation itself fell back, and no file in `internal/gatecli` tests `len(derived.share.modules)`.
The texts the ruling names still say the opposite: the summary's first Design decisions bullet reads "a widely used type selects many classes rather than falling back".
The ruling's assertion in `TestGateTest_ScopeFlows` is absent too.

### [MEDIUM] A narrowed .NET tier that matches no selected class still builds

**Location:** `internal/gatecli/dotnetscope.go#dotnetShare`

**Issue:** Carried from round 1, where the parent held it.
Ruling arbiter-r1-6043ca accepts the gap, and the vstest counter passes a run that discovers no test, so the landing pays one build and never fails for this reason.
No added entry settles it, so it is carried as a decision.

### [BLOCKING] Added comments name diff_only and shared_build bare

**Location:** `internal/gatecli/doc.go:91`

**Issue:** `PATTERN-config-key-names` asks that a comment or doc name a config key in full, `<module>.<dotted path>`.
The fix round added five comment lines in `internal/gatecli/doc.go` and `internal/gatecli/scope.go` that write `diff_only` or `shared_build` alone, while the lines beside them write `gate.tiers.<tier>.diff_only` in full.
The key-name enforcement test scans string literals only, so no gate catches these.

## Rejected

- `internal/gateslot/tiers.go:320` still passes the literal `"diff_only"` to `refuse` beside the new `TierDiffOnlyLeaf` constant; the line predates the range and lies outside the changed files, so an incremental round raises no finding on it.
- High risk keeping a `diff_only` tier whole on every key of scope `all`, not just `finalize`, was settled by round 1's F4 fix and is stated in the summary.
- A .NET narrowed run that discovers no test passes its tier, per the vstest counter's zero-test path the ruling cites, so the empty-share skip cannot fail a landing.

## Focus departures

- "Does a .NET narrowed run that builds and discovers no test pass or fail its tier? Read the vstest counter's zero-test path." I took the answer from ruling arbiter-r1-6043ca, which cites `internal/gatecli/countersdoc.go:62-65`, and did not read the counter's code myself.
