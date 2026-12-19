---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/websterengine/bracketflow_test.go#TestBracketFlow
    summary: "Deleting suspect_test.go left rules of internal/runplan with no test: the commit body names runplan's own tests as their holder, and runplan has no test of suspect.go"
    fix: "The untested code is internal/runplan/suspect.go. Add two steps to TestBracketFlow or TestResetFlow. (1) A run whose batches ran out of number order (batch 2 started at c0 and ended at c1, batch 1 started at c1 and ended at c2), asserting that accept-audit judges a path against c2 and that reset --to start plans c0 and reset --to last-batch-head plans c2. (2) A step with geom.PaneCwd set to a subdirectory of the pair's worktree, asserting that a pending finding naming a relative path (and one with ../) is judged against that file. That step also covers the suspect blob that TestRecoverBatch_SuspectEvidence does not check under a subdirectory pane cwd. Both are unverified as failing once the code is broken. D7 keeps a test until a row or flow holds its rule, and runplan's lack of a test means no lower package holds these."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/websterengine/resetflow_test.go:72
    summary: "The 'a merge in progress refuses' step still passes with the mid-merge guard removed, and it is now the only real-git test of that guard"
    fix: "The step merges with --no-commit, which stages side.txt, so the foreign-dirt check refuses the reset whether or not refuseMidMerge runs. Set r.deps.Standalone = true in the step before wantRefusal, since a standalone reset refuses no tracked dirt, so only the merge guard can refuse. TestRefuseMidMerge and its linked-worktree case were deleted, and record-batch, recover-batch and the re-check have no other real-git test of the guard. Also add to TestBracketFlow's re-check step a merge in progress that must return an error and leave the batch failed. That the changed steps fail with the guard removed is unverified."
    origin: handler
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/websterengine/bracketflow_test.go#TestBracketFlow
    summary: "No test drives ClassifyViolation's parent-write branches over real git any more, so the innermost-worktree, other-worktree and linked _lym rules are held by nothing"
    fix: "Add a step to TestBracketFlow that calls the exported websterengine.ClassifyViolation over the rig's pair: a parent write to a tracked file of the pair and one to a tracked file of the hub's prime worktree are correctness; an ignored file of the pair is policy; a write through the pair's _lym link target is correctness; with a worktree nested inside the pair's checkout, an ignored file of the nested worktree judged under the nested geometry is policy. The webstercore rows cover the choice over the facts only; the facts, including the skip of an enclosing worktree, are computed in internal/websterengine/audit.go. The Loosened-Check reason (the test called the wrapper's scratch-repository builder) is a fixture problem that the rig solves."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/websterengine/verifyflow_test.go#TestVerifyGateFlow
    summary: "No test runs a verify that fails through NewVerifyGate to its failure result, so a red run passing the gate, or a wrong report or fixer route, goes unnoticed"
    fix: "Add a step to TestVerifyGateFlow with a gate command that always exits 1: the first arrival returns not passed and not Terminal after two runs, and writes verify-gate.yaml at websterengine.VerifyGateReportPath with attempt 1 and fixer fork; a second arrival with no new commit writes fixer cold. readVerifyGateReport is unexported, so expose it through internal/websterengine/export_test.go. The existing flow reaches only a dirty tree, a clean pass, a flaky rerun and merge refusals, while the arrival and run dispatch in internal/websterengine/verifygate.go was rewritten in this diff and the report is what the cold fixer reads."
    origin: handler
  - id: F5
    severity: MEDIUM
    class: decision
    location: internal/webstercli/verbs_test.go#TestBracketVerbs_FabricSyncFailureKeepsSavedState
    summary: "Loosened-Check trailers drop assertions that no other test holds and give no measured cause: verb envelope keys, batch gates kept across recovery, verify-gate report contents and the card hint"
    fix: "Leave the removals in place and defer to the run's parent. The affected assertions are record-batch's failure envelope flags, the archived_report, rename_tool_missing and plan_drifted fields, begin-batch's recovery_exhausted field, accept-audit's next field, the EarlierBatchGates carried by a recovery attempt (the trailer cites coverage blocks, which see no assertion), and the fix-commit notes and card hint of the verify-gate report. The reasons given are a count of tests or lines, a stand-in or coverage, not a measured cause for dropping the check. The parent either accepts the loss or names which of these a kept test must assert again."
    origin: handler
  - id: F6
    severity: LOW
    class: scope
    location: internal/websterengine/auditledger.go:290
    summary: "batchFabricReferenceEvidence's accept-audit --batch choices are proven through real git but were not moved into webstercore, so no tier0 row holds them"
    fix: "Add to internal/webstercore/audit.go a step function over plain facts (failed with uncheckable entries, all pathless fabric references, start commit recorded, HEAD at or above it, tree clean, every command read-only) that names the read due next, have batchFabricReferenceEvidence in internal/websterengine/auditledger.go ask it, keeping the refusal words and read order, and table it in TestAuditRules. D2 moves audit-acceptance rules that a test proves through git."
    origin: lens:code-scope
  - id: F7
    severity: LOW
    class: scope
    location: internal/webstercli/verbs_test.go:1217
    summary: "TestPersistentPreRunE_BatcherSelection still builds its own hub with hubforge.CopyHub instead of the package rig"
    fix: "Move the test onto newCLIRig (internal/webstercli/broadrig_test.go) in place of its hubforge.CopyHub call, using the rig's hub and Location; D4 allows no other hub builder apart from the kept tier2 and tier3 tests, the wrapper tests and the standing fakes, and this test is none of them. Unverified: whether any of its cases needs a hub with no pair."
    origin: lens:code-scope
  - id: F8
    severity: LOW
    class: design
    location: internal/webstercli/resetflow_test.go#TestResetVerbFlow
    summary: "The tented step's no-broker case asserts only ok false, which a removed broker check would likely still produce"
    fix: "In the step 'a tented session is refused before any lock', assert that the report-head envelope's error names the missing broker (the word broker), as other steps of this flow already match error parts. Unverified: what RunKindWith answers on the rig's runner when the check is removed, which I did not read."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: internal/websterengine/gitscratch_test.go:4
    summary: "Test file headers still describe a fakeGit default and tier1 run-level tests that the cut removed"
    fix: "Rewrite the closing sentence of the headers of internal/websterengine/gitscratch_test.go, recordbatch_git_test.go and recoverbatch_git_test.go so it no longer says every other behaviour is tested over fakeGit or spawns no process. In runlevel_helper_test.go drop 'and tier1', and in runlevel_test.go drop the claim that it runs as a Tier 1 test."
    origin: lens:code-affected-set
  - id: F10
    severity: NIT
    class: consistency
    location: docs/research/no-fake-other-modules/webster-shed.md:32
    summary: "The outcome.yaml and summary.md row lists recoverbatch_test.go and omits runlevel_test.go"
    fix: "In that row's Test files cell replace recoverbatch_test.go with runlevel_test.go."
    origin: lens:code-affected-set
---

The production moves read as behaviour-preserving, and the correctness lens found no defect in them.
The findings concern what the cut stopped testing.
I ran no test or build.

### [MEDIUM] Deleted suspect tests had no holder in runplan

**Location:** internal/websterengine/suspect.go (deleted `suspect_test.go`; code in `internal/runplan/suspect.go`)
**Issue:** The commit body of card 15 names "`runplan`'s rules" as a holder, but no test file in the tree references `SuspectBlobs`, `TrackedRel`, `RunEvidenceBases`, `CheckSuspectPaths` or `CheckRecoveredSuspects` by name.
`recoverbatch_git_test.go` and the flows reach some of them.
Picking the run's start and last head by ancestry rather than batch number is not reached: every kept scenario's ancestry order matches its number order or ends in the same refusal.
Relative-path resolution under a subdirectory pane cwd was explicitly not moved.

### [MEDIUM] Mid-merge step cannot fail for the guard

**Location:** internal/websterengine/resetflow_test.go, step "a merge in progress refuses"
**Issue:** `merge --no-ff --no-commit` leaves a staged `side.txt`, which `ForeignDirt` refuses on its own, and the step asserts only that some error came back.
The other `refuseMidMerge` call sites run over `fakeGit`, which always answers no merge.

### [MEDIUM] Violation severity over real worktrees is untested

**Location:** internal/websterengine/audit.go, `ClassifyViolation`
**Issue:** `TestClassifyViolation` was deleted whole.
`TestOtherWorktrees` keeps the probe, and the core rows keep the choice over facts, but no test asserts the facts the adapter computes: which directories are run directories, which other worktree claims a write, and link resolution.
A wrong policy answer lets a Master write into another worktree pass as a warning.

### [MEDIUM] A failing verify is never driven through the gate

**Location:** internal/websterengine/verifygate.go, `newVerifyGate`
**Issue:** `verifyflow_test.go` is the only test that calls `NewVerifyGate`, and none of its steps has a run that fails twice.
The core rows prove `ChooseAfterVerifyRun` and `RouteFailure`, not that the gate turns their answers into a failed result and a report.

### [MEDIUM] Dropped assertions with no measured cause

**Location:** internal/webstercli/verbs_test.go and the deleted `internal/websterengine/verifygate_test.go`
**Issue:** The `Loosened-Check` trailers of commits `ba950b705` and `af4734de8` name assertions that no kept test holds.
Their reasons are sizes, stand-ins and coverage, and the decision record asks for the removal only where a row or flow holds the rule.

### [LOW] accept-audit --batch rules stayed in the engine

**Location:** internal/websterengine/auditledger.go:290
**Issue:** The choices are still made in `batchFabricReferenceEvidence` with no core row, although D2 moves the audit-acceptance rules that tests prove through git.

### [LOW] A kept table test builds its own hub

**Location:** internal/webstercli/verbs_test.go:1217
**Issue:** D4's one-rig criterion has no exemption for it.

### [LOW] No-broker refusal is not distinguished

**Location:** internal/webstercli/resetflow_test.go, tented step
**Issue:** Any failure of the report-head reset in the tent satisfies the assertion.

### [LOW] Stale test file headers

**Location:** internal/websterengine/gitscratch_test.go:4 and the headers the fix names
**Issue:** The diff made these statements false.

### [NIT] Inventory row lists the wrong file

**Location:** docs/research/no-fake-other-modules/webster-shed.md
**Issue:** `writeContractFiles` is used by `runlevel_helper_test.go` and `runlevel_test.go` only.

## Rejected

- code-scope 1, `TestBracketVerbs_FabricSyncFailureKeepsSavedState` as a new use of barred stand-ins: it folds base tests that already ran on `failingFabricOpen` and the same fixture, such as `TestBeginBatchCmd_FabricSyncFailureWayForward`.
- code-scope 3, the deleted empty-`WebsterDir` and `NeverMatches` tests: internal misuse and a constant answer, which carry no rule a row or flow must hold.

The affected-set fork reports that it wrote `lens-as-*.txt` lists under `.scratch/` by shell redirect; they are left in place.
