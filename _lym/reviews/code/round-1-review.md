---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/counters.go:96
    summary: The farm gate still passes over the host git tests' skip "tenter does not enforce here", the Goal's first farm case, and the change description's claim that the Landlock case already held is unproven
    fix: "In internal/gatecli/counters.go, add the alternative `\\btenter does not enforce here\\b` to missingCapabilitySkip, so the regex reads `\\bLandlock\\b|\\buser bus\\b|\\bapproval store\\b|\\bskipped inside a farm run\\b|\\btenter does not enforce here\\b`, and add a line to its doc comment saying the reason may say tenter does not enforce one of its layers here. The skip text is the one internal/fabricengine/broadhostgit_linux_test.go:193 and internal/tenting/agentpolicy_hub_linux_test.go:102 print through t.Skipf(\"tenter does not enforce here: %s\", check.NotEnforced). It names tenter's layers in lower case, such as `namespaces (user namespaces are restricted)` (internal/tenting/tenting_test.go:695), so `\\bLandlock\\b` does not match it. In internal/gatecli/counters_test.go TestCounters, add a TestJ event row with output `    j_test.go:11: tenter does not enforce here: namespaces (user namespaces are restricted)\\n` and a skip event. Add it to wantOut, raise wantCounts to discovered 10 and skipped 10 and wantTestsRun to 10, and add its toolSkip entry. Extend internal/gatecli/farmdoc.go:249-250 and docs/gate-farm.md:358-359 with the same case. In _lym/landing/summary.md, replace the sentence \"The Landlock case therefore already held on the current tree.\" with one saying the host git tests skip with \"tenter does not enforce here\", which the matcher missed, and that the change now matches it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/guardscan.go#recordingTests
    summary: Recording tests are found only by their own file's import of a recording kit, so landingshed's TestPRReview_Call and TestPRReview_Wait are missed. Both replay session-start-stop through the helper newPRSessionWorld in another test file, so a stale recording only they replay still passes --guards beside targets
    fix: "In internal/gatecli/guardscan.go recordingTests, make two passes per package directory. The first pass parses every `_test.go` file. For each file that importsRecordingKit accepts, it collects the names of its top-level functions that are not tests (FuncDecl with Recv nil and a name not starting with `Test`), such as newPRSessionWorld in internal/landingshed/prreview_session_test.go:94. The second pass takes each top-level test (as parsedTestTiers lists it, tier at most guardTierCap) whose own file imports a kit, or whose body, walked with ast.Inspect, calls one of those helper names as a plain identifier. Update recordingTests' doc comment and the stepsdoc.go Importers paragraph (\"Such a test's file imports ...\") to say that a test calling a helper declared in such a file of its package counts too. In internal/gatecli/scope_test.go TestRecordingTests, add files `d/helper_test.go`, which imports example.com/m/internal/testkit/tmuxrec and declares `func world() { _ = tmuxrec.X }`, and `d/user_test.go`, whose TestUses requires tier 0 and calls world(). Pass `./d` and want `\"d\": {{Name: \"TestUses\", Tier: 0}}`. That the new row fails on the current code is unverified."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/cardtiers.go#unrunEditedTestLines
    summary: A changed test whose tier a run of the call covers, but whose package that run does not hold or whose name the call holds back, is never named as unrun. An example is a tier1 test in a dependent package when the batch key runs tier1 over the cards' packages alone (scope.go ownPackageTiers)
    fix: "Pass the plan, or the per-tier sets of worktree-relative package dirs its non-guard, non-vet runs hold, from runTest (internal/gatecli/run.go:290) into unrunEditedTestLines. A test of a tier outside notRun then counts as unrun as well when no run of that tier, or of a tier covering it, holds the test's dir in an invocation. Build the dir as path.Join(invocation.dir, strings.TrimPrefix(target, \"./\")), and treat an invocation with no targets as holding every dir. It also counts when its name is in request.held. Add a TestUnrunEditedTestLines row for each case. That run invocations' targets carry module-relative package arguments is unverified: tierRun.invocations was not read for a --card tier1 run of ownPackageTiers."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/cardtiers.go#unrunEditedTestLines
    summary: A changed tier1 //lym:guard test that the card call's guard step ran is still named as a test this call does not run, since notRunTiers leaves guard runs out
    fix: "In unrunEditedTestLines, drop from each tier's names every test that sc.guards[tier] lists under the same package, once sc.guards is filled. sc.guards keys are module-relative to sc.guardDir, so compare against path.Join(sc.guardDir, key) for a guardDir other than \".\". runTest at internal/gatecli/run.go:290 already passes the scanned sc, so no new argument is needed. Add a TestUnrunEditedTestLines row whose scope's guards hold `{1: {\"a\": [\"TestTier1\"]}}` for a changed a/x_test.go of tier1, with tier1 in notRun, and want no line for it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/cardtiers.go:170
    summary: tierTestsCall falls back to `lym gate test --tier N` with no package when the tier's command takes targets but lacks {args}, and for the tmux tier tmuxTierRefusal refuses that call from a run agent, so the printed way forward is a refused call
    fix: "In tierTestsCall, split the fallback. A command without targets (`!gateslot.HoldsTargets(tier.Command)`) keeps `lym gate test --tier N`. A command that holds targets but no `{args}` returns `lym gate test <-C moduleDir >--tier N <target>`, with the same -C rule as the narrowing branch and no `-run`. Update the doc comment and the stepsdoc.go sentence \"or `--tier <n>` alone for a command that cannot narrow\" to match. Add a TestUnrunEditedTestLines row with a tier whose command is `go test {targets}`, wanting `... way forward: lym gate test --tier N ./a`."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/tiers.go:63
    summary: The vetStep field comment still says the vet run covers a --card scope's packages, but the diff also uses it for the tier0 run over the change's importers and over the packages --guards beside targets reaches
    fix: "Reword the comment at internal/gatecli/tiers.go:63 to: `// vetStep marks a run of go vet under a tier's build tag: over a --card scope's packages, or over the packages a change can break that no listed run holds.`"
---

### [BLOCKING] The farm gate passes over the host git tests' tenter skip

**Location:** `internal/gatecli/counters.go:96`

**Issue:** The Goal's first farm case is host git tests that skipped on a farm host without the Landlock ABI.
Those tests skip with `tenter does not enforce here: <layers>` (`internal/fabricengine/broadhostgit_linux_test.go:193`, `internal/tenting/agentpolicy_hub_linux_test.go:102`).
tenter prints its layers in lower case, such as `namespaces (...)` and `landlock`, so the case-sensitive `\bLandlock\b` does not match.
The skip still becomes no tool skip, and a farm pass stands without these tests.
The change description says the Landlock case already held on the current tree, but gives no measurement, and the code read does not bear it out.

### [MEDIUM] Recording replays through a helper in another test file are missed

**Location:** `internal/gatecli/guardscan.go#recordingTests`

**Issue:** `importsRecordingKit` looks only at a test's own file.
In `internal/landingshed`, a package the Goal names, `TestPRReview_Call` (`prreview_test.go:159`) and `TestPRReview_Wait` (`prreview_wait_test.go:137`) replay `session-start-stop` through `newPRSessionWorld`.
That helper is declared in `prreview_session_test.go:94`, calls `tmuxrec.PlaySession` and fails on unanswered calls at cleanup.
Neither test's file imports tmuxrec, so `--guards` beside targets does not run them.
A recording left stale on a path only they replay passes the targeted call, the failure the Goal describes.

### [LOW] Unrun report misses tests of a covered tier outside the run's packages

**Location:** `internal/gatecli/cardtiers.go#unrunEditedTestLines`

**Issue:** The report decides "not run" by tier number alone, through `notRunTiers`.
In two cases a tier counts as run while the changed test is not run:
the listed run of that tier holds only some packages of the scope, as the batch key's `ownPackageTiers` does;
or the call holds the test back.
The card gate is then still read as having run a test it never ran.

### [LOW] A tier1 guard test the guard step ran is reported unrun

**Location:** `internal/gatecli/cardtiers.go#unrunEditedTestLines`

**Issue:** `notRunTiers` leaves guard runs out (`tiers.go:665-672`).
The card guard step runs a scope package's guard test whose tier no listed tier is or covers.
When the edited tier1 run is not planned, under `--no-carry` or `carry: false`, a changed tier1 guard test it ran is still printed as not run.

### [LOW] The fallback way forward names no package for a targets-taking tmux tier

**Location:** `internal/gatecli/cardtiers.go:170`

**Issue:** A tier command holding `{targets}` but no `{args}` gets `lym gate test --tier N`.
For tier2, the tmux tier, `tmuxTierRefusal` (`run.go:422-430`) refuses that call from a run agent, since the command takes targets and the call names no package.

### [NIT] vetStep comment is stale

**Location:** `internal/gatecli/tiers.go:63`

**Issue:** The field comment says the vet run is over a --card scope's packages.
The diff now also plans the tier0 importer vet run and the vet run `--guards` beside targets adds through it.

## Rejected

- code-affected-set's LOW, that `unrunEditedTestLines` sits behind no scope kind (PATTERN-language-table): the call does nothing unless `sc.changesRead` is set, and only the Go kind's own card derivation sets it. The existing `withEditedTiers` beside it uses the same gate, so this adds no kind-less branch.
