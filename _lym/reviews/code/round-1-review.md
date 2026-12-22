---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gitrepo/pushdestination.go#moveTrackingRef
    origin: handler
    summary: "The tracking-ref move does not merge onto 7fb00112a: a trivial merge-tree of HEAD and that commit conflicts in moveTrackingRef, where the commit inserts its in-process write."
    fix: "Keep the shape of the block that precedes the last runChecked, so lines stay unchanged around the commit's insertion point. After the switch that returns for trackingRefNothing and trackingRefDelete, write `if move == trackingRefReadAncestry { newer, err := r.IsAncestor(sha, current)`, set facts.ancestryRead and facts.currentDescends, then `if err != nil || chooseTrackingRefMove(facts) == trackingRefKeep {` followed by `return err`, `}`, `}` and the unchanged `_, err = r.runChecked(...)` line. chooseTrackingRefMove stays as it is. Check with `git merge-tree --trivial-merge 255c945f48646f30b8c6296984d00b969416bd0a HEAD 7fb00112a`. That the reshaped code merges cleanly is unverified."
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/fabriccli/remove_test.go#TestRemover
    origin: "lens:code-affected-set"
    summary: "No test now holds that remover.run returns before the teardown when the origin reconcile or the local board read fails; the deleted ReconcileErrorRefusesWithNoTeardown row did, and the fabriccore rows pin only the choice."
    fix: "Add rows to the existing TestRemover table, with reconcileErr and localErr fields that the two stubs return. ReconcileErrorRefusesWithNoTeardown: reconcileErr set, wantCalls gone, reconcile, wantErr its text. LocalReadErrorRefusesWithNoTeardown: gone true, localErr set, wantCalls gone, local, wantErr its text. The zero wantRequest and the call list assert that no teardown ran. Unverified by a run that the rows fail once the `choice.Refusal != nil` return in remove.go is removed."
  - id: F3
    severity: MEDIUM
    class: consistency
    location: internal/gitrepo/flows_integration_test.go#TestRemoteRefsLockFlow
    origin: "lens:code-affected-set"
    summary: "The lock flow weakens two concurrency checks: 4 writer pairs became 3 under a trailer that names no cause, and 4 child push processes became 3 with no trailer."
    fix: "Restore the counts. In ConcurrentFetchesAndPushesAllSucceed use `errs := make([]error, 8)` and `for i := range 4`. In CoalescedPushesShareOneLockAcrossGoroutinesAndProcesses use `outputs := make([][]byte, 4)`. Run `lym gate test --tier 1 ./internal/gitrepo`."
  - id: F4
    severity: MEDIUM
    class: consistency
    location: internal/gitrepo/pull.go:38
    origin: "lens:code-affected-set"
    summary: "Two comments in pull.go say pull_test.go enforces that no raw stderr leaks, and one justifies a pinned raw-git site by it; the diff deletes pull_test.go and no test holds the check."
    fix: "At pull.go:38 and in the gitexec:raw comment at pull.go:43, drop the references to pull_test.go and to test enforcement. Keep the statement that raw stderr stays out of the error and that the reproduction command stands in for it."
  - id: F5
    severity: MEDIUM
    class: consistency
    location: docs/research/no-fake-other-modules.md:12
    origin: "lens:code-affected-set"
    summary: "The outcome line says the landing, teardown and fabric CLI stand-ins that a real module over a hub could replace went; landingshed removed none, and the pairteardown inventory rows say Not removed."
    fix: "In this file's outcome and in the matching index entry in docs/research/README.md, replace the added clause with one that is true of the tree: the landing, teardown and fabric CLI packages gained flows over real hubs, and the stand-ins their narrow tests build on remain."
  - id: F6
    severity: MEDIUM
    class: decision
    location: internal/gitrepo/flows_integration_test.go#TestPushAndFetchFlow
    origin: "lens:code-affected-set"
    summary: "Assertions the plan asks to remove went with no measured cause: TestPull's no-fatal and git -C checks, TestRemoteURL's remote-name check, and the absent-text checks of TestChangeAnchor's deleted rows."
    fix: "Leave the removals in place and defer this finding to the run's parent."
  - id: F7
    severity: LOW
    class: design
    location: internal/landingcore/gate.go#judgeHeadFailure
    origin: "lens:code-correctness"
    summary: "A gate key whose highest tier is 0 now words a head failure as 'the pr-review gate failed' instead of 'failed at tier 0', since TopTier 0 means none was read."
    fix: "Add a TiersListed bool to GateResultFacts, set it in verifyGate.judge where it sets TopTier from a non-empty list, and switch the rule's case on TiersListed. In gate_test.go set TiersListed on the row 'head takes the top tier' and add a row with TiersListed and TopTier 0 that names 'at tier 0'."
  - id: F8
    severity: LOW
    class: design
    location: internal/landingshed/finalize_batch.go:603
    origin: handler
    summary: "failAsCulprit still decides 'spent on an earlier failure' inline, while NextFixStep holds the same rule as FixEndSpentRepaired and only its row is tested."
    fix: "Set gate.repairedEarlier from landingcore.NextFixStep(landingcore.FixFacts{Last: landingcore.FixGate, Spent: rec.Spent, Cap: fz.deps.Config.FinalizeFixAttempts, Judged: rec.Judged != \"\", ChargedSinceJudged: rec.Spent != rec.JudgedSpent}) == landingcore.FixEndSpentRepaired."
  - id: F9
    severity: LOW
    class: design
    location: internal/fabriccore/removeverdict.go#RemoveOriginUnreachable
    origin: handler
    summary: "RemoveOriginUnreachable returns its argument, so it decides nothing and its two rows are tautological."
    fix: "Delete the function, its two TestRemoveVerdict rows, the askUnreachable case and the notConfigured and wantUnreachable fields. In reconcileForRemove test `errors.Is(err, gitrepo.ErrRemoteNotConfigured)` alone."
  - id: F10
    severity: LOW
    class: consistency
    location: internal/fabriccore/ownership.go#PathOwnershipFacts
    origin: handler
    summary: "The comment says a zero fact proves nothing, but PathProofUntrackedTrackedAt with every other field zero is accepted, since Tracked false and nil read errors raise no objection."
    fix: "Reword the comment: a zero positive fact proves nothing, while Tracked and the read errors raise no objection when zero, so a caller makes those reads before it asks."
  - id: F11
    severity: LOW
    class: scope
    location: docs/benchmarks/test-cut-landing-fabric.md:102
    origin: "lens:code-scope"
    summary: "The record's card 21 entry names autorun_test.go and finalize_landingrecord_test.go among the kept landingshed tests to be listed as kept with a reason, and the figures file does not list them."
    fix: "In the landingshed part of Deleted tests add TestFinalize_AutorunFiles, TestFinalize_LymDirsOutsideTheAnchor and TestFinalize_LandingRecordAndIndexRow as kept, each with the rule no row or flow holds."
  - id: F12
    severity: NIT
    class: consistency
    location: internal/gitrepo/doc.go#Tests
    origin: "lens:code-affected-set"
    summary: "doc.go says broadrig_test.go builds the scratch repositories and remotes of every test, but gogit_test.go, treepack_integration_test.go and the tree stream flow init their own."
    fix: "Say that broadrig_test.go builds the package's shared scratch repositories and remotes."
---

No finding is BLOCKING.
The moved Finalize, PR review, fabric and teardown rules matched the old code on the cases run, apart from F7.
`go vet` passed on the seven touched packages.
`lym gate test --upto 1` over them passed: 5306 passed, 0 failed, 3 skipped.

### [MEDIUM] The push move conflicts with 7fb00112a

**Location:** `internal/gitrepo/pushdestination.go`, `moveTrackingRef`
**Issue:** Card 17 requires the move to merge onto that commit.
`git merge-tree` shows one conflict, between the removed keep-newer block and the inserted in-process write.
A resolution by hand can drop the write.

### [MEDIUM] No test holds that a refused read stops the removal

**Location:** `internal/fabriccli/remove_test.go`, `TestRemover`
**Issue:** The remaining rows are all teardown cases.
Without the early return in `remover.run`, a failed reconcile would reach the teardown of a destructive verb.

### [MEDIUM] Concurrency checks run with fewer writers

**Location:** `internal/gitrepo/flows_integration_test.go`, `TestRemoteRefsLockFlow`
**Issue:** The trailer's figure, a passing run of the weakened step, is no cause for weakening it.
The drop in child processes has no trailer, and no card asks for either.

### [MEDIUM] pull.go cites a deleted test

**Location:** `internal/gitrepo/pull.go:38`, `:43`
**Issue:** The comments claim enforcement that no longer exists.
The flow step asserts only the refusal and the unmoved HEAD.

### [MEDIUM] The research outcome overstates what went

**Location:** `docs/research/no-fake-other-modules.md`, `docs/research/README.md`
**Issue:** The claim contradicts the inventory rows and the figures file's Deleted tests section.

### [MEDIUM] Requested removals have no measured cause

**Location:** `internal/gitrepo/flows_integration_test.go`, `internal/fabriccli/anchor_test.go`
**Issue:** The plan asks for these wording checks to go, and no figure in the range names a cause.

### [LOW] Tier 0 is read as no tier

**Location:** `internal/landingcore/gate.go`, `judgeHeadFailure`
**Issue:** The old code worded any non-empty tier list with its maximum.

### [LOW] A rule is decided twice

**Location:** `internal/landingshed/finalize_batch.go:603`
**Issue:** The `NextFixStep` row tests a copy that the culprit path does not run.

### [LOW] An identity function counts as a rule

**Location:** `internal/fabriccore/removeverdict.go`, `RemoveOriginUnreachable`
**Issue:** Its rows cannot fail on any change of behaviour in the CLI.

### [LOW] The ownership facts comment is wrong

**Location:** `internal/fabriccore/ownership.go`, `PathOwnershipFacts`
**Issue:** The engine makes every read, so no current path is accepted wrongly.
The comment on a destroy-gate rule promises a safety the rule does not have.

### [LOW] Kept tests are not all named

**Location:** `docs/benchmarks/test-cut-landing-fabric.md`, Deleted tests
**Issue:** The record's card 21 entry asks each kept test it names to be listed.

### [NIT] doc.go overstates the rig

**Location:** `internal/gitrepo/doc.go`
**Issue:** Some tests still build their own repositories.

## Rejected

- `pattern/PATTERN-loom-core.md` naming `landingshed`: the record counts `landingcore` rows as `landingshed`'s tests and D10 changes no PATTERN entry.
- The batten run directory step accepting any error: the step removes the directory and the removal then succeeds, so the refusal is pinned to it; the reason text is wording.
- No trailer for the `StoppedVerdictRefusesWithNoTeardown` row: the pair-life flow holds the stopped refusal over real state.
- Stand-ins that D4 names still standing: the record's last entry defers the second cut, and D4, D7 and the card 21 entry hold for this run.
