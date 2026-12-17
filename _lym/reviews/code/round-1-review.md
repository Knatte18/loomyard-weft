---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/changereach.go#importersOf
    summary: "the vet run that compiles a change's importers lists one module at a time, so no root-module importer of a changed lymnet package is compiled"
    fix: "Make importersOf list importers across module boundaries. In internal/impactset add an exported function beside DependentPackages that takes the worktree root and per-module package arguments, builds one graph of the root module and every NestedModules(root) module with listPackages (as deriveTargetSet does) and returns the dependents per module; moduleGraph.moduleTargets already splits a set that way. listPackages and moduleGraph are unexported, so the function must live in impactset. Have importersOf (internal/gatecli/changereach.go) use it and drop the passed packages per module as it does now. Leave cardDependents and DependentPackages as they are, since the plan keeps a card's scope inside one module. Add one assertion to an existing gate or impactset test that a changed nested-module package names its root importer."
    origin: "lens:code-correctness"
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/gatecli/redfirst.go:374
    summary: "red-first runs a changed lymnet test as ./lymnet/<pkg> from the root module, which holds no such package, so the verdict is unjudged"
    fix: "Make the Go overlay red-first run a test of a nested module in that module. In redFirstCall.run (internal/gatecli/redfirst.go), place each package group by impactset.NestedModules(c.root): for a group under a nested directory set run.dir to that directory and spell run.targets relative to it. changedTestsAt passes the root goModule to testreach.ChangedTests, and testreach builds ChangedTest.Package from that module path, while go test reports the nested module's own import path; give such tests the nested module's import path (impactset.ModulePath of its directory), or judgeRedFirst will not match the failed names. Add the case to an existing red-first test. Unverified, since the path was read and not run: the exact go error from the root, and that the overlay needs no change (its keys are absolute paths)."
    origin: "lens:code-affected-set"
  - id: F3
    severity: LOW
    class: consistency
    location: lymnet/testkit/testmain/testmain_test.go:80
    summary: "the lym:guard marker on TestEveryTestPackageCallsTheTestMain marks nothing, as the PATTERN-test-speed bullet this diff adds says"
    fix: "Delete the `//lym:guard` line above TestEveryTestPackageCallsTheTestMain. impactset looks for guard markers in the root module alone. The TestMain half of the check is already held for lymnet packages by the root guard TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain."
    origin: handler
  - id: F4
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-isolation.md:220
    summary: "a repository document and two comments or reason strings the diff adds name the other task lymnet-farm-layer"
    fix: "Replace the task name with what it will do, at each site. pattern/PATTERN-test-isolation.md line 220: say `internal/testkit/farmkit` is exempt until the kit moves into the module. internal/testkit/enforcement_test.go, the moduleTestkitImporter comment: say the exemption ends when the kit moves into the module. cmd/lym/testonlycode_linux_test.go, networkLaterPart: word it as `; its production caller is not written yet`, and rename the constant if the name no longer fits."
    origin: handler
  - id: F5
    severity: LOW
    class: consistency
    location: contracts/specs/loom-plan-spec.md:112
    summary: "the plan spec still says a test file's tier is named by tiergate.Require alone, while the gate and the card refusal also accept tiercheck.Require"
    fix: "In contracts/specs/loom-plan-spec.md, in the `Create` test-file rule, say the tier is the one its test functions name in their opening `tiergate.Require` call, or `tiercheck.Require` in the network module, matching testTierWayForward in internal/loomshed/testtier.go."
    origin: "lens:code-affected-set"
  - id: F6
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-isolation.md:29
    summary: "two pattern sentences left in place contradict the module bullets the diff adds beside them"
    fix: "pattern/PATTERN-test-isolation.md line 29: say every `TestMain` in the package calls `tmuxkit.Main`, or `testmain.Main` in lymnet. pattern/PATTERN-test-speed.md line 43: say the packages are read from each test's `tiergate.Require`, or `tiercheck.Require` in the network module."
    origin: "lens:code-affected-set"
  - id: F7
    severity: NIT
    class: consistency
    location: docs/overview.md:303
    summary: "the new lymnet tree entry lists the three moved packages and omits netdirs and spawn, which lym imports too"
    fix: "In docs/overview.md, add `netdirs/` (the names of the release, peer and farm directories, files, ports and accounts) and `spawn/` (the module's process starts, logged through a function lym hands in) under the `lymnet/` entry."
    origin: "lens:code-affected-set"
---

### [MEDIUM] Root importers of a changed lymnet package are not compiled

**Location:** `internal/gatecli/changereach.go:45-70`, `internal/impactset/dependents.go:21`, `internal/gatecli/scope.go:421-438`

**Issue:** A key of scope own, a low-risk key and the card key name a change's importers for a vet run.
`importersOf` asks `DependentPackages` once per module, and that lists the one module alone.
A changed `lymnet/peerengine` signature so compiles no importer in `internal/gatecli`, `internal/farmserve` or `cmd/lym`, and the call can pass with the root module broken.
Before the move these packages were in the root module and their importers were compiled.

### [MEDIUM] Red-first cannot judge a test of the nested module

**Location:** `internal/gatecli/redfirst.go:373-375`, `internal/gatecli/gomodule.go:91-101,136-150`, `internal/gatecli/tiers.go:361-366`

**Issue:** `goModuleOf` returns the root module, and `isModulePackage(".", "lymnet/...")` is true, so a changed `lymnet` test is spelled `./lymnet/<pkg>`.
The run sets `run.dir` to the root, and with a directory set the explicit targets are not split by module.
The tests moved out of `internal/` could be judged before this diff.

### [LOW] A guard marker that marks nothing

**Location:** `lymnet/testkit/testmain/testmain_test.go:80`

**Issue:** Guard markers are read in the root module alone.
The marker suggests a narrowed gate runs this scan when another package changes, and none does.

### [LOW] Another task named in the diff

**Location:** `pattern/PATTERN-test-isolation.md:220`, `internal/testkit/enforcement_test.go:23`, `cmd/lym/testonlycode_linux_test.go:35`

**Issue:** The rubric bars a changed repository document from naming another task, and the comment rule bars a task reference in code.

### [LOW] The plan spec names one tier check

**Location:** `contracts/specs/loom-plan-spec.md:112`

**Issue:** A planner reading the spec is told a `lymnet` test file's tier comes from a kit that file cannot import.

### [LOW] Two stale pattern sentences

**Location:** `pattern/PATTERN-test-isolation.md:29`, `pattern/PATTERN-test-speed.md:43`

**Issue:** Each still states the root module's kit as the rule for every package, next to a new line saying otherwise.

### [NIT] Overview omits two public module packages

**Location:** `docs/overview.md:303`

**Issue:** `lym` imports `netdirs` and `spawn`, and the module's tree entry names neither.

## Constraint conflict

Several PATTERN entries name a lym package as the owner of a concern: `PATTERN-lym-files` (locks, links, temp, path names), `PATTERN-gitrepo-client-boundary` (git) and `PATTERN-child-processes` (the logger).
The module's files do that work through their own owners, which a literal reading of those entries forbids.
The decision record's D4 asks for exactly these owners and says those lym entries stay as they are, and the plan leaves `PATTERN-network-module` to a later part.
The module cannot import the named lym packages, so no change to the diff could meet the literal reading.
This review reads those entries as binding lym's own code and raises no finding; the conflict is stated here as the constraints section asks.

## Rejected

- `cardDependents` widens a card's scope inside one module only: plan card 17 states that bound.
- `PATTERN-network-module` is not added: the plan's `what-waits-for-later-parts` decision, and the declared changes list does not carry it.
- The `Pattern-Departure: PATTERN-tolerant-records` trailers: the entry does require `internal/state`, so they hold.
