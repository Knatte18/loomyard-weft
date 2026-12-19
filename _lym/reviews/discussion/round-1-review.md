---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: "_lym/discussion/decision-record.md#D11"
    summary: "D11's prescribed `go run ./cmd/testtiming -redundancy -pkg ...` run refuses before measuring: the report header names the tags `integration,tmux`, the mode defaults to `tier0,tier1,tier2`, and the `-pkg` values lack the `./` a go pattern needs"
    fix: "Rewrite D11's Decision with the exact command and the tool facts it rests on, pinned. (1) Spell the patterns `./internal/websterengine,./internal/webstercli,./internal/webstercore`: `splitPatterns` (cmd/testtiming/splice.go:23) hands each value to `go list` unchanged, and `go list internal/websterengine` answers that the package is not in std. (2) State that a `-pkg` run splices into `docs/benchmarks/test-redundancy.md` and that `requireSameTags` (cmd/testtiming/splice.go:34, called at cmd/testtiming/redundancy.go before measuring) refuses any tag set other than the header's `integration,tmux` (docs/benchmarks/test-redundancy.md:3), pinned by `TestSpliceReport` and `TestSpliceReportRejectsReportWithoutTagsHeader` in cmd/testtiming/splice_test.go. (3) Pick one way through and state its result: either pass `-tags integration,tmux`, and state that `tierSelection` (cmd/testtiming/main.go:220) ignores tags that name no tier, so the run judges tier0 tests only and the tier1 flows of D5 and D6 land under the section's no-coverage list as skipped; or drop D11 and its `Review:` criterion and name the stale whole-report header as a follow-up note, since a whole-report rewrite touches every package's section and lies outside Scope. Recommended: the first, which still makes the criterion's 'names no deleted test' true. (4) Name the run's stderr line `redundancy: <pkg> (<n> tests)` (cmd/testtiming/redundancy.go:274) as the evidence it reached each named package. Update the D11 bullet of `## Acceptance criteria` to match."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: "_lym/discussion/decision-record.md#D3"
    summary: "D3 exempts the scripted master behind `MasterHandle` and the scripted verify closures as not stand-ins, but both are stand-ins for repository modules by `PATTERN-test-stand-ins` and its inventory, and D5's run-level flow would add a new test on the scripted master"
    fix: "In D3, drop the two exemption clauses for 'the scripted master, starter and stopper behind `websterengine.MasterHandle`' and 'the scripted verify and gate-fixer closures'. Ground: MasterHandle's one production filler is `*shuttleengine.Run`, returned by both `runnerMasterStarter` adapters (internal/webstercli/cli.go:189, internal/loomcli/cli.go:266), so a scripted handle simulates `shuttleengine`; docs/research/no-fake-other-modules/webster-shed.md:27 lists `runFakeStarter`, `runFakeHandle` and `erroringStarter` as stand-ins for `shuttleengine.Runner` with the replacement 'a real runner, as `realMasterStarter` does', and line 30 lists `gateFake`'s `verify`, `readLog` and `changedPaths` seams as stand-ins for `verifytree` and git, replaced by `verifytree.Verify` over a scratch repository at tier1; line 36 keeps only `gateFake`'s `outcome`, `head`, `recordPreFix` and `commitLog` seams as the module's own. Keep the clock, sleeper and id source exemption, and add the `gateFake` own-closure seams of line 36 by name. In D5, change the run-level flow to drive `Run` through `realMasterStarter` (internal/websterengine/runlevel_test.go:41, used at :329) over a real `shuttleengine.Runner`, and the verify-gate flow to run `verifytree.Verify` over the rig's repository. State that the existing tests built on the listed stand-ins stay as standing fakes only until a row or flow holds their rule, as `PATTERN-test-stand-ins`' Standing fakes section allows, and that no new test uses them. Unverified: whether `realMasterStarter`'s runner can reach every Master outcome the run-level flow needs without an LLM; if it cannot, the outcome cases go to core rows. Update D10's background summary of D3 and the D3 acceptance criterion to match."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: "_lym/discussion/decision-record.md#D4"
    summary: "D4's one external rig cannot replace the scratch-repository builders of the engine's internal-package tier1 tests, which call unexported code, and the record names no home for the git wrapper's own probe tests"
    fix: "Add to D4 the fate of the tier1 tests in `package websterengine`: `gitwrap_test.go` and `gitwrap_unix_test.go` (they pin the module's own `Git` implementation, the unexported wrapper in gitwrap.go, through `gitwrapNewScratchRepo` and `gitkit`), and `reset_integration_test.go`, `verifygate_integration_test.go`, `batchfail_integration_test.go` and `suspect_test.go`, all `package websterengine` (checked by their package clauses). An internal test cannot import the external rig, and an internal rig cannot import `internal/hubforge`, which imports `websterengine` (go list -deps ./internal/hubforge). Recommended: exempt the wrapper's boundary tests and keep one internal scratch-repository builder for them, since the wrapper is I/O no core row reaches; and state that each of the other internal tier1 tests either becomes a step of a D5 flow through the exported API, or has its rule moved into a `webstercore` row before it is deleted, per D7. Change the D4 acceptance criterion's exemption from 'bar those of the kept tier2 and tier3 tests' to also name the wrapper's boundary tests."
  - id: F4
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: "_lym/discussion/decision-record.md#D9"
    summary: "D9 reads `git_calls` from `lym gate report`'s newest cost with no `--slug`, so the figure can be another worktree's run of the same package"
    fix: "In D9, read each figure with `lym gate report --slug test-cut-webster` right after the prescribed whole-package tier1 call, and state the call's test count and start time beside the figure. Ground: `package_costs[].latest` (internal/gatecli/report.go, `packageCostRows`) takes the newest record of every slug on this machine unless `--slug` is passed; without it the report shows tier1 latest `git_calls` 1936 and 2149 today, from runs that are not this task's, and with `--slug test-cut-webster` it shows no latest cost yet. Other runs that touch `internal/webstercli`, among them the task the first open risk names, can write a newer cost between this task's call and the read. Update the D9 acceptance criterion to name the `--slug` read."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: "lens:interactions"
    location: "_lym/discussion/decision-record.md#D3"
    summary: "D3's 'no tier0 test leaves the engine geometry's `Git` field nil' cannot hold once `fakeGit` is gone and no other stand-in is allowed, and it contradicts the kept tier0 tests that build a `Geometry` without `Git` and never read git"
    fix: "Replace D3's last sentence and the matching clause of the fifth acceptance criterion with: no tier0 test reaches a git read through the geometry. Name its check: each package's tier0 `git_calls` in `lym gate report --slug test-cut-webster` `package_costs` stays 0, as both packages' tier0 rows show today. Ground: `Geometry.Git` nil means the real repository on disk (internal/websterengine/geometry.go:85); tier0 tests such as internal/websterengine/webstergeom_test.go:72 and internal/websterengine/planbaseline_test.go:32 build a `Geometry` without `Git` and read no git, and D2's kept pure tests and D6's tier0 tables keep such tests."
  - id: F6
    severity: LOW
    class: decision
    origin: handler
    location: "_lym/discussion/decision-record.md#Open risks"
    summary: "The PATTERN headroom risk is a conflict with concurrent runs only the parent can settle, and the record does not name the runs"
    fix: "For the run's parent: PATTERN.md is 13,470 bytes against its 15,564-byte headroom line, and the running or ready test-cut tasks (test-cut-shuttle, test-cut-reed, test-cut-dobby-batten, test-cut-board-creel-slack, test-cut-shed, test-cut-loom-plan, test-cut-cli-misc, test-cut-gate-report, test-cut-landing-fabric, test-growth-guard) may each add an entry of similar length. Choose: accept that this task adds `PATTERN-webster-core` and a later landing shortens entries, or fold the webster split into one shared test-cut PATTERN entry that a single task adds. In the record, name those runs in the open risk."
---

### [BLOCKING] D11's redundancy run refuses as written

**Location:** `_lym/discussion/decision-record.md#D11`

**Issue:** Run as written, D11's command is refused before it measures anything.
The existing report was generated under the tags `integration,tmux` (`docs/benchmarks/test-redundancy.md:3`), and `-redundancy` defaults to `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19`).
A `-pkg` run splices into the existing report, so `requireSameTags` refuses the mismatch and writes nothing.
The refusal's own ways forward each have a cost the record does not state.
Passing `-tags integration,tmux` makes `tierSelection` fall back to tier0, so the new tier1 flows show as skipped.
Deleting the report forces a rewrite of the whole module.
The patterns are also spelled without `./`, which `go list` rejects.
This is an unpinned tool fact: every later round would have to rerun the experiment.
Three lenses raised it; the `./` spelling, which bound-breaker and walkthrough also raised as a separate MEDIUM, is merged into this finding.

Focus verdict: a run session may perform the command.
The shell guard's raw-go deny matches `go test`, `go build` and `go vet` only (`internal/shellguard/rows.go:550-580`), and `gate.refuse_raw` is empty in the Go template.
`PATTERN-test-speed` names `cmd/testtiming` as one of the two things that run outside `lym gate test`, holding one gate slot.
None of the run limits refuses it.
The `-pkg` section-rewrite behaviour is pinned by `PATTERN-test-speed` and by `TestSpliceReport` in `cmd/testtiming/splice_test.go`.

### [BLOCKING] D3's stand-in exemptions contradict PATTERN-test-stand-ins and its inventory

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** D3 calls `MasterHandle` an interface several modules fill, but its only production filler is `*shuttleengine.Run`, which both `runnerMasterStarter` adapters return.
A scripted master therefore simulates `shuttleengine`.
D3 also calls the scripted verify closures gate closures that many modules fill.
The stand-in inventory that `PATTERN-test-stand-ins` points to lists both as stand-ins for repository modules, with real replacements (`docs/research/no-fake-other-modules/webster-shed.md:27,30`).
D5's run-level flow, "driven through its `MasterHandle` seam with a scripted master", would be a new test on a stand-in, and the pattern says no change adds one.
D10 would carry the false exemption into the new PATTERN background.
The repository already has `realMasterStarter` over a real runner (`internal/websterengine/runlevel_test.go:41`), so the record has a real path to take.

### [MEDIUM] D4's external rig leaves the engine's internal tier1 tests homeless

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `gitwrap_test.go`, `reset_integration_test.go`, `verifygate_integration_test.go`, `batchfail_integration_test.go` and `suspect_test.go` are all in `package websterengine`.
They build their own scratch repositories and call unexported code.
An internal test can reach neither the external rig nor `hubforge`.
The wrapper's probe tests pin the module's own `Git` implementation, which no core row reaches.
D4 as written bans their builders, while D7 keeps a test until a row or flow holds its rule, so the two decisions conflict over these files.

### [MEDIUM] D9's newest cost is hub-wide, not this run's

**Location:** `_lym/discussion/decision-record.md#D9`

**Issue:** Without `--slug`, `package_costs[].latest` is the newest record of any slug on this machine.
D9's test-count evidence proves that a whole-package run happened, but not that the figure read came from that run.
The rest of D9 holds.
The tier1 figures and tier2 baselines it cites match `lym gate report` today, and the tier1 latest of 1936 against the tier2 baseline of 1870 is inside `gate.package_count_margin` 0.2.
`lym gate baseline raise <package>... --reason` exists as D9 names it.

### [MEDIUM] D3's nil-`Git` rule cannot be met

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** Once `fakeGit` is deleted and no other stand-in is allowed, the only way to set `Git` is the real wrapper, which behaves the same as nil.
Tier0 tests that build a `Geometry` and read no git already exist, and D2 and D6 keep them.
The intent is that tier0 reaches no git, and the tier0 `git_calls` count of 0 checks exactly that.

### [LOW] PATTERN headroom across the concurrent test-cut runs is the parent's call

**Location:** `_lym/discussion/decision-record.md#Open risks`

**Issue:** The open risk names a conflict with other runs but none of the runs.
The discussion stencil's Step 4 sends such a conflict to the parent through the review, so this finding carries it there.

## Rejected

- Walkthrough's note that the tier0 `verifygate_test.go` tests become tier1 flow steps once `fakeGit` goes: it raised no finding of its own, and F2's fix moves the verify-gate flow onto `verifytree.Verify` over the rig.
- Bound-breaker's unverified doubt that a tier1 run is judged against the tier2 baseline: `PATTERN-test-speed` states the lowest covering tier's baseline judges it, and no reviewer read code that contradicts this.
- A deferred-research finding on D2's "at least these families" with "the plan maps each one": D2 gives the test for which rules move, the rubric's Do-not-flag list covers incomplete enumeration, and the discussion stencil bars the writer from exhaustive research. Walkthrough ran `reconcileReportHead`'s ancestry walk through D1's next-read protocol and found it expressible with no extra or reordered reads.
- Test-economy objections to D5, D6 and D8: each flow is one family's broad test, the parent-merge wedge broke before, the verify-parity test guards a landing verdict, and the builder-call cap is a guard modelled on `internal/loomcli/builderbudget_test.go`. The acceptance criteria name each added test's intent and tier (rows tier0, flows tier1, caps tier0) and each doc statement (`doc.go`, the PATTERN background, the redundancy report) as `Review:` bullets.
