---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/claudecli/machine.go:329
    summary: operatorLaunchInTenter refuses on any failed shuttle config load, also when the hub's default layer leaves shuttle.tenting off, a case the board entry does not ask to change
    fix: "Two choices for the run's parent. (a) Accept the wider refusal as the writer's design decision (parity with CodeRunConfinement, which already refuses on any failed load), recorded as a ruling; the code stays as it is. (b) Narrow it: in operatorLaunchInTenter, on a LoadConfig error, read the hub's default layer of the shuttle module alone and refuse only when that layer turns shuttle.tenting on or cannot itself be read; otherwise keep the pre-diff warnOperatorUnconfined warning and return launch unchanged. Unverified for (b): that configengine offers a single-layer read of the default layer outside LoadOrTemplate; the summary claims it does not, and this review did not read configengine to settle it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/test_integration_test.go:1677
    summary: no test pins that runTest sets goNotices from a Go hub's config; deleting run.go:124 leaves every test green while Go hubs lose the started lines the hardener's live gate counts
    fix: "In TestGateTest_UnsetDirFollowsTheAnchor, after the first passGate call (line 1677, a hub on scenarioConfig's default go scoper running tier0, tier2 and tier6), assert that gateslot.ParseStartedLines(g.stderr.String()) returns one entry per tier run, with Run values tier0, tier2 and tier6 in order, and extend the test's doc comment with one line saying a Go hub's tier runs print their started lines. Unverified: the exact Run label of each entry (runLabel output) and whether tier6's run reports a started line; read runLabel in internal/gatecli before writing the expected values."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/hardenshed/live.go:60
    summary: LiveDeps.Run's doc still says Refused is a refusal before any tier ran, but on a hub without Go extras hardenLiveRun now sets Refused for a call that ran tiers and then halted with an ok false envelope
    fix: "Reword the LiveDeps.Run doc line at internal/hardenshed/live.go:60 so Refused is the error of a call that halted with an ok-false envelope and printed no started line, which on a Go hub means before any tier ran. Add one line to hardenLiveRun's doc comment (internal/loomcli/hardenwiring.go:275-276) saying that on a hub of another language a call that ran tiers and then halted with such an envelope also reads as refused."
---

The diff makes both changes the board entry asks for.
`lym claude` no longer starts unconfined on a failed shuttle config load.
The trimpath line and the started line now ride the row's Go extras kind, and every production route reaches `runTest`, which sets the flag: CLI `test`, `RunGate`, all red-first kinds, copies, farm and detached front.
The gate half of the first goal point needed no change: the pre-diff `CodeRunConfinement` already returned an error on a load failure, and `resolveConfinement` turns it into a refusal for both `gate test` and `gate red-first`.
Both commits carry a `Root-Cause:` trailer naming the defect each removes.

### [MEDIUM] lym claude refuses even when the default layer leaves tenting off

**Location:** `internal/claudecli/machine.go:329`

**Issue:** The board entry's What to build is conditional: "With the hub's default layer saying the switch is on, a load that fails on an upper layer still confines, or refuses the call naming the way forward".
The diff refuses on every failed load.
With the default layer off and a broken local or worktree file, `lym claude` used to start after a warning, and it now refuses.
The entry does not license that change.
The change description's reason, that the default layer cannot be read on its own once the stack fails, is the writer's claim and no ruling.
It may well be the right call, given the gate's parity, but the call belongs to the parent.

### [MEDIUM] Go-hub presence of the notices is pinned only by hand-set requests

**Location:** `internal/gatecli/test_integration_test.go:1677`

**Issue:** `TestRunTierCopies` and `TestRunFarmAttemptJudgesOnTheCallersSide` set `goNotices: true` by hand.
`tiers_test.go` calls `trimpathLine` directly, and the dotnet test pins only absence.
No test drives `runTest` on a Go hub and checks that started lines still print.
Remove `request.goNotices = cfg.GoExtras()` at `run.go:124` and the suite stays green.
Yet on a Go hub `hardenshed.reportRun` would then read `Started` 0, `NewLiveGate` would mark every round red, and `hardenLiveRun` would misread failed runs as refusals.
The propagation is behaviour the diff adds, and its break corrupts the hardener's run state, so it warrants one assertion in an existing broad Go-hub test.

### [LOW] LiveDeps.Run's Refused contract left stale on non-Go hubs

**Location:** `internal/hardenshed/live.go:60`

**Issue:** The diff narrowed `hardenLiveRun`'s doc to the Go-hub case but left `LiveDeps.Run`'s promise, "a refusal before any tier ran is LiveRun.Refused", as it was.
On a hub of another language there is no started line, so a call that ran a failing tier and then halted with an `ok:false` envelope, such as a later tier's refusal in `report` or a failed slot acquisition, reads as refused.
`NewLiveGate` then returns an error instead of writing a red report.
The behaviour change itself is LOW: the hardener's stray-cover check reads `tmuxkit.Main(`, so harden campaigns are a Go-hub flow, and the change description names the effect.
The stale contract is what needs fixing.

## Rejected

- affected-set F1 (`docs/overview.md:769` silent on the new refusal): the overview's line on `lym claude` states only that the switch starts the operator's session under `tenter run`, and lists none of its failure modes, the existing policy refusal included. Nothing it says is now false. The behaviour is documented where the package's failure modes live, in `internal/claudecli/doc.go:46`.
- code-correctness F1 (`hardenLiveRun` misreads a non-Go failed run as refused): the same defect as F3. It is merged there, located at the stale contract, since changing the Go-hub-only stray-cover flow is outside the entry's scope.

## Focus departures

- Focus entry 3 ("Settle whether the gate calls already refused on a failed shuttle config load before this diff, on every route that runs a shell, and whether a test pins that."): settled that they did, through `resolveConfinement` for `gate test` and `gate red-first`, and through `hubgeom.CodeRunConfiner` for webster's Verify line. No test pins the gate's refusal on a load failure: `TestCodeRunConfinement` has no load-failure row, and no gatecli test writes a refused layer. That behaviour predates the diff and the diff does not change it, so under the rubric's test-economy rule its missing test is no finding. No departure in substance, recorded for completeness.
