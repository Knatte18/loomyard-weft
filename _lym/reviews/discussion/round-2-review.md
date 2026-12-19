---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D10
    summary: "D10, the `## PATTERN changes` bullet, the PATTERN `Review:` criterion, Scope's PATTERN bullet, open risk 2 and the auto-mode assumption still add `PATTERN-webster-core`, which the parent's added entry 'No PATTERN entry of its own for the webster cut' rules out; Finalize would write the declared entry into the heddle store against that ruling"
    fix: "In _lym/discussion/decision-record.md: (1) Replace D10 with a decision that adds only the `webstercore` section, with its closed import set, to `pattern/PATTERN-leaf-packages.md`, leaving that entry's line unchanged, and that adds no PATTERN entry and no background file, citing the added entry 'No PATTERN entry of its own for the webster cut'. (2) Delete the `## PATTERN changes` section whole; the discussion spec (loom-discussion-spec.md, 'A record without the section is valid') allows a record without it, and Finalize writes each declared bullet into the heddle store, so the bullet must go. (3) In `## Scope`, change the bullet 'A new PATTERN entry for the split, its background file, and a `webstercore` section in the leaf-packages background' to 'A `webstercore` section in the leaf-packages background'. (4) Replace the acceptance criterion on `pattern/PATTERN-webster-core.md` with 'Review: the `webstercore` section of `pattern/PATTERN-leaf-packages.md` states its closed import set (D10), and `PATTERN.md` gains no entry'. (5) Drop open risk 2, which the added entry settles. (6) In `## Auto-mode assumptions`, change 'D1, D3 and D10' to 'D1 and D3'. In _lym/discussion/support-log.md, change Q5's auto-pick to 'no; the parent's added entry rules out a PATTERN entry of this task's own'."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D5
    summary: "D5's run-level flow, driven through `realMasterStarter` over a real `shuttleengine.Runner` 'across its batches and its gate', cannot be built: the only runner a test has sits on `shuttlefake.Reed` and `shuttlefake.Engine`, stand-ins for `reedengine` and `claudeengine`, and no recorded LLM stand-in exists, so no Master ever begins a batch; the parent's added entry 'D3 exempts no stand-in of another module' prescribes this flow"
    fix: "For the run's parent, who prescribed the flow in the added entry 'D3 exempts no stand-in of another module'. Facts: `realMasterStarter` (internal/websterengine/runlevel_test.go:41) is used only at runlevel_test.go:329, over `shuttleengine.NewRunner(masterReed, shuttlefake.EngineSet(&shuttlefake.Engine{}), ...)`, in the tier0 `TestRun_RefusesBeforeSpawn`, and its doc says it exists 'so a test reaches shuttle's own Start refusals'. docs/research/no-fake-other-modules/webster-shed.md:10-11 classes `shuttlefake.Engine` and `shuttlefake.Reed` as stand-ins for `claudeengine` and `reedengine`, and docs/research/no-fake-other-modules.md:25 says the LLM stand-in 'does not exist yet'; `internal/testkit/llmkit` is used only by tier3 smoke tests. A batch begins only when a Master agent calls the webster verbs. Choose one. (a) Accept the gap: D5 drops the run-level flow; every run-level outcome after the spawn becomes a `webstercore` row, as the added entry's last sentence already allows; the pre-spawn refusals stay in the existing tier0 `TestRun_RefusesBeforeSpawn` as a standing fake until the LLM stand-in exists; the acceptance criterion on D5's flows drops the run level. (b) Build what is missing: the recorded LLM stand-in below the engines and tmux that `PATTERN-test-stand-ins` describes, before the flow is written; that kit lies outside this task's Scope and would be a follow-up note this flow waits on."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D3
    summary: "D3's no-new-use list and the fifth acceptance criterion name only `websterengine`'s stand-ins, so D6's bracket flow can fold fix-plan and fix-verify, which spawn a fixer agent reachable only through `shuttlefake.Reed` and a hand-written reply, into new flow tests on stand-ins `PATTERN-test-stand-ins` bars"
    fix: "In _lym/discussion/decision-record.md: (1) In D3, add to the stand-ins that stay only as standing fakes and that no new test uses: `shuttlefake.Reed` and `shuttlefake.Engine` (stand-ins for `reedengine` and `claudeengine`, docs/research/no-fake-other-modules/webster-shed.md:10-11), and the CLI's stand-ins of webster-shed.md's webstercli rows: `verbsFakeMasterStarter` and `verbsDiedMaster` (:42), the `failingInstructionFiles`, `reedUp` and `openFabric` error closures (:46), the hand-written gate and fabric config text (:48) and the hand-written report, `outcome.yaml` and fixer reply text (:49). (2) In D6, take fix-plan and fix-verify out of the bracket verbs' flow: `internal/webstercli/fixplan.go:25-30` and `internal/webstercli/fixverify.go:40-51` start a fixer through `c.starter` and `c.reed`, and their tests reach it only by a hand-written reply (`fixverify_test.go:70`) and `fx.Reed.Strands = nil` (`fixverify_test.go:81`); state that their existing tests stay as standing fakes until a `webstercore` row or a flow without an agent holds their rule, per D7's last-but-one sentence. (3) Extend the fifth acceptance criterion's 'no new test uses' clause to the stand-ins (1) adds."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:existing-paths
    carries: F5
    location: _lym/discussion/decision-record.md#D3
    summary: "D3's tier0 `git_calls` check, and D9's figures, read `package_costs` right after a gate call that may be carried; a carried record holds no `PackageCosts`, so on the gate-green final tree the read returns an older record of the slug, possibly from a pre-cut tree, and D3 names no evidence that tells them apart"
    fix: "In _lym/discussion/decision-record.md: (1) In D3 and the fifth acceptance criterion, make the whole-package tier0 call `lym gate test --no-carry --tier 0 <package>` and require that the figure's `latest.measured` equals that call's start time, named beside the figure. (2) In D9 and its acceptance criterion, make each before and after tier1 call with `--no-carry`. Ground: `reportCarried` (internal/gatecli/run.go:743-745) writes a record with `Carried: true` and no `PackageCosts`; `checkCosts` (internal/gatecli/ratchet.go:219-234) is their only writer; `runReport` (internal/gatecli/report.go:328-331) keeps the newest costed record as `latest`; `lym gate test --help` documents `--no-carry` as 'run every tier of the call even where its last green run covers the unchanged tree', and it is not one of `changesCost`'s cost flags (internal/gatecli/emptytier.go:32-46), so `newRatchetPolicy` (ratchet.go:81-82) keeps the ratchet on and the run records its costs."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F3
    location: _lym/discussion/decision-record.md#D4
    summary: "D4's list of the engine's internal tier1 tests leaves out `internal/websterengine/auditseverity_test.go`, a tier1 `package websterengine` test that calls `gitwrapNewScratchRepo`, so it has no stated fate and D4's claim that only the wrapper's boundary tests call that builder after the cut is false"
    fix: "In D4 of _lym/discussion/decision-record.md, replace the enumerated list 'The other internal tier1 tests, `reset_integration_test.go`, `verifygate_integration_test.go`, `batchfail_integration_test.go` and `suspect_test.go`, all `package websterengine`,' with the rule 'Every other tier1 test in `package websterengine`, outside `gitwrap_test.go` and `gitwrap_unix_test.go`,', keeping the rest of the sentence. Ground: internal/websterengine/auditseverity_test.go:5 is `package websterengine`, `TestClassifyViolation` (:21) opens with `tiergate.Require(t, 1)` and calls `gitwrapNewScratchRepo` (:23), and the file has a second tier1 test at :156; its rule, violation classification over tracked or ignored paths, is in D2's move list."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
    answer: "D3 drops both exemptions and names `gateFake`'s own seams; the premise the fix left unverified, that a real runner reaches the run level's outcomes, is false and is raised as F2 of this round."
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-19): No PATTERN entry of its own for the webster cut'; the record's text that still contradicts it is F1 of this round."
---

### [BLOCKING] The record still adds the PATTERN entry the parent ruled out

**Location:** `_lym/discussion/decision-record.md#D10`

**Issue:** The parent's added entry "No PATTERN entry of its own for the webster cut" says this task adds no `PATTERN-webster-core` entry and no other PATTERN entry.
D10 (decision-record.md:183-191) still adds it with a background file.
`## PATTERN changes` (:271-273) still declares it, and the Review criterion (:267) still checks it.
Scope's PATTERN bullet (:19), open risk 2 (:249), the auto-mode assumption (:243) and the support log's Q5 (support-log.md:79) still rest on it.
The declared bullet is mechanical: per the discussion spec, Finalize writes each declared change into the hub's heddle store once the code lands, and this round's own prompt already lists `PATTERN-webster-core` as a declared addition.
Open risk 2 is a risk that the added entry settles; by the rubric, that makes it a consistency finding whose fix drops the line.

### [BLOCKING] D5's run-level flow cannot run without stand-ins or an LLM

**Location:** `_lym/discussion/decision-record.md#D5`

**Issue:** `realMasterStarter`'s only runner is built over `shuttlefake.Reed` and `shuttlefake.Engine` (internal/websterengine/runlevel_test.go:328-329), which the inventory classes as stand-ins for `reedengine` and `claudeengine` (webster-shed.md:10-11).
The recorded LLM stand-in "does not exist yet" (no-fake-other-modules.md:25).
A batch begins only when a Master agent calls the webster verbs.
A flow on that runner therefore adds new uses of standing fakes and still never reaches a batch or the gate.
Without them, the flow cannot start at all.
The flow comes from the parent's added entry "D3 exempts no stand-in of another module", so dropping it is the parent's call.

### [BLOCKING] D3's no-new-use rule leaves the CLI's stand-ins open, and D6 folds agent-spawning verbs into a flow

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** D3's list (decision-record.md:70-74) and the fifth criterion (:257-258) name only engine stand-ins.
D6's bracket flow includes fix-plan and fix-verify.
Both start a fixer through `c.starter` and `c.reed` (internal/webstercli/fixplan.go:25-30, fixverify.go:40-51), and today their tests reach the fixer only by a hand-written reply and a scripted `shuttlefake.Reed` (fixverify_test.go:70, :81).
A new flow test over those steps is a new use of stand-ins for `shuttleengine`, `reedengine` and the agent's output, which `PATTERN-test-stand-ins` ("No change adds a stand-in this rule forbids") bars.
The webstercli rows of the inventory (webster-shed.md:42, :46, :48, :49) are the list D3 omits.

### [MEDIUM] Cost reads after a carried gate call are not that call's

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** This carries prior F5.
The check it asked for is now named, but it cannot tell its own figure from an older one.
A carried tier writes a record with no `PackageCosts` (internal/gatecli/run.go:743-745), and `latest` is the newest costed record of the slug (internal/gatecli/report.go:328-331).
D3's tier0 call on the final tree, which earlier gates already held green, is the carried case, and D3 names no start-time evidence.
D9 names that evidence, but it gives no way to get a measured run when its call is carried.

### [MEDIUM] D4 leaves `auditseverity_test.go` without a fate

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** This carries prior F3.
The fix enumerated four internal tier1 test files and missed a fifth: `internal/websterengine/auditseverity_test.go` (`package websterengine`, `tiergate.Require(t, 1)` at :22 and :156, `gitwrapNewScratchRepo` at :23).
D4's sentence "no test but the wrapper's boundary tests calls `gitwrapNewScratchRepo`" is therefore false, and the D4 criterion's "no other fixture builder" has no stated path for this file.
A rule over the class, in place of the list, closes the gap.

## Rejected

- Walkthrough F-W2's location `#D6`: kept as F3, located at D3 because D3's stand-in list is the changed hunk and the site most of the fix edits; the D6 edit is part of the same fix.
- Interactions finding 3, MEDIUM, CLI stand-ins in D3: the same defect as F3, merged into it.
- Bound-breaker finding 1's fix, which adds `shuttlefake` to D3's list: that part is in F3; the run-level choice is F2's.
- Existing-paths, bound-breaker and walkthrough MEDIUM carry findings on D3 and D9: one defect, kept once as F4, carrying prior F5.

Focus directives, each reached:
D11's command runs as written.
The `./` patterns are right, and the tags equal the report header's `integration,tmux`.
`tierSelection` selects tier0 only, so the tier1 flows are listed with `ReasonSkipped`.
The stderr line at cmd/testtiming/redundancy.go:274 is printed per package with tests, and the hub's `refuse_raw` is `go test` only.
D9's `--slug` read keeps only this task's records (`reportKeeps`, internal/gatecli/report.go:177); its remaining gap is the carry case in F4.
The D3, D5 and D10 stand-in question is answered by F2 and F3, and D10's added-entry conflict by F1.
The D4 and D7 compile question holds: the rig is external, the wrapper tests keep their internal builder, and the one gap is F5.
The D3 tier0 `Git` check is answered by F4.
