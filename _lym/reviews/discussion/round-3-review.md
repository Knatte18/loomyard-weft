---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
    answer: "The added entry 'D5 drops the run-level flow' settles the call, but D5's main text still holds the run-level flow bullet."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: "_lym/discussion/decision-record.md#D5"
    summary: D5 still lists the run-level flow through realMasterStarter, which the added entries 'D5 drops the run-level flow' and 'Round-2 calls' drop
    fix: "In _lym/discussion/decision-record.md: (1) In D5 delete the bullet that starts 'the run level: a run driven through `realMasterStarter`' with its continuation line 'a Master outcome that runner cannot reach without an LLM goes to a core row instead'. (2) Below the list add: 'The run level has no flow: every run-level outcome after the spawn is a `webstercore` row, and the pre-spawn refusals stay in `TestRun_RefusesBeforeSpawn`.' (3) In D2's family list add the run-level outcomes after the spawn. The ruling, from the added entry 'D5 drops the run-level flow': 'D5 drops the run-level flow bullet; no new test drives Run through realMasterStarter. Every run-level outcome after the spawn becomes a webstercore row'."
  - id: F6
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md#D3"
    summary: "D3 now bars shuttlefake.Reed and shuttlefake.Engine from new tests, so the batch-bracket flows of D5 and D6 and D5's parent-merge wedge cannot be built: record-batch needs a fork audit, and the engine's recover spawn or attach needs a starter or a reed"
    fix: "In _lym/discussion/decision-record.md apply the parent's recorded rule ('Round-2 calls': 'outcomes that need an agent go to core rows') to these steps. (1) In D5 narrow the batch-bracket bullet to begin-batch, the failed-batch re-check (websterengine.RecheckFailedBatch) and accept-audit, and remove 'suspect evidence and the uncommitted-paths prompt' and the parent-merge wedge bullet from the new flows. (2) In D6 narrow the bracket bullet to begin-batch, recover-batch's re-check path and accept-audit, and remove record-batch and the secret-path guard (it sits in RecordDeps.SecretPaths). (3) Say where each removed step lives: its choices are `webstercore` rows (D2), and its wiring stays held by the existing tests on shuttlefake, kept as standing fakes until the LLM stand-in exists: internal/websterengine/recordbatch_git_test.go, recoverbatch_git_test.go and parentmerge_test.go, TestRecordBatchCmd_Envelope in internal/webstercli/verbs_test.go, and the existing secret-path tests; moving one onto the rig is no new use of its stand-ins. (4) In the acceptance criteria replace 'the parent-merge wedge among them' with a clause that TestParentMergeBetweenForkCommitAndRecordBatch is kept and passes with unchanged expected values, and align Q4 in support-log.md. Unverified: that accept-audit over seeded findings runs on the real claudeengine with no transcripts, and which existing test holds the secret-path guard through record-batch (secretpaths_test.go and secretpaths_wiring_test.go were not read)."
  - id: F7
    severity: BLOCKING
    class: consistency
    location: "_lym/discussion/decision-record.md#D3"
    summary: The added entries keep TestRun_RefusesBeforeSpawn as the existing tier0 standing fake, but its fixture is built on fakeGit and fakeIndex, which D3 and the fifth acceptance criterion delete
    fix: "In _lym/discussion/decision-record.md: (1) In D3, change the first sentence so `fakeGit`, `fakeIndex` and `fakeDelta` are deleted except what `TestRun_RefusesBeforeSpawn` builds on, which stays with it at tier0 as a standing fake until the LLM stand-in exists (added entries 'D5 drops the run-level flow' and 'Round-2 calls'); no new test uses it, and every other test on them is replaced as D3 says. (2) Give the same exemption in the fifth acceptance criterion's 'No test file ... declares a hand-written implementation' clause, in D4's 'replaces every hub, scratch-repository and seed fixture builder' sentence and the matching criterion (the builder is newRunFixture in runlevel_helper_test.go), and in the Scope bullet that lists `fakeGit` and the `planindex` fakes as deleted."
---

## Findings

### [MEDIUM] D5 still lists the dropped run-level flow

**Location:** `_lym/discussion/decision-record.md#D5`

**Issue:** The parent ruled the round-2 finding in scope, and two added entries answer it.
D5's main text was not changed, so the record asks for the flow and drops it.
The later entries say which wins, which is why the severity is lowered.

### [BLOCKING] The batch-bracket flows need the stand-ins D3 bars

**Location:** `_lym/discussion/decision-record.md#D3` (broken sites: D5's batch-bracket and wedge bullets, D6's bracket bullet)

**Issue:** `RecordBatch` audits fork transcripts through `AuditEngines` (`internal/websterengine/recordbatch.go:385-420`),
and `ClassifyAttribution` refuses a call with no counted fork transcript (`internal/websterengine/audit.go:518-521`).
The only engines a test has for a successful record are `shuttlefake.Engine`,
or `claudeengine` over transcripts the test places itself.
`docs/research/no-fake-other-modules/shuttle-reed.md` lists the `fork-*.jsonl` testdata as hand-written,
and `docs/research/no-fake-other-modules.md` says the LLM stand-in does not exist.
The engine's recover spawn goes through `Starter`, which the tests fill with a runner over `shuttlefake`
(`internal/websterengine/recoverbatch_helper_test.go:92`).
Its attach path still calls `gatefixer.StrandLive(deps.Reed, …)` and `deps.Stopper.StopStrand`
(`internal/websterengine/recoverbatch.go:962` and `:996`).
The uncommitted-paths prompt is read from `shuttlefake.Engine.LastPrompt` (`recoverbatch_git_test.go:297`),
and the wedge test records through `shuttlefake.EngineSet` (`parentmerge_test.go:72`).
The round-2 fix that added both fakes to D3's bar caused this.
The arbiter settled only recover-batch's spawn path in D6.

### [BLOCKING] The kept pre-spawn test stands on fakes D3 deletes

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** `TestRun_RefusesBeforeSpawn` (`internal/websterengine/runlevel_test.go:316`) builds on `newRunFixture`,
which takes `newFakeGit()` and `indexOver(git)`, the latter returning the `planindex` fake
(`internal/websterengine/runlevel_helper_test.go:160-175`).
One of its cases expects the text `unknown commit`, which is `fakeGit`'s own error (`gitfake_test.go:262`).
The added entries keep that test at tier0 as it is.
D3 and the fifth criterion delete what it stands on, so a plan cannot meet both.

## Focus verdicts

- PATTERN entry: D10, Scope, the criterion, open risks, the auto-mode assumptions and Q5 agree with the parent's entry.
  No `## PATTERN changes` section remains, and the `webstercore` leaf section with its standard-library-only set is still required.
- D5 run level: the answer the parent recorded is not applied to D5's text (F1).
- D3 and D6 stand-ins: the bar is complete for fix-plan and fix-verify, but the bracket flows still need barred stand-ins (F6).
  The verify-gate flow is buildable through the exported `NewVerifyGate`.
- Cost reads: D3's tier0 figure is tied to its call, since `internal/gatecli/report.go` dates both `latest.measured`
  and the `tier_runs` row from the record's `Start`.
  D9's figures rest on `--no-carry` and the read right after the call.
- D4 internal tier1 tests: the rule covers every tier1 test in `package websterengine`, `auditseverity_test.go` included,
  and the claim about `gitwrapNewScratchRepo` callers holds.

## Rejected

- D9 names the call's start time without matching it to `latest.measured`, as D3 does: below BLOCKING, so not raised in this incremental round.
