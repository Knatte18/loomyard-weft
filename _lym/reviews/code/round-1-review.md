---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/record.go:235
    summary: "The secret file check counts files the parent branch added as the batch's own when a parent merge lies in the batch's range, and then tells the parent to rewrite history the batch did not make."
    fix: "Leave the parent branch's own commits out of the range. (1) In internal/gitrepo/gitrepo.go give AddedFilesInCommits a variadic last parameter `exclude ...string`, refuse an invalid SHA in it with ErrInvalidSHA like the other two, and pass each one to git log as `^<sha>` after base..head and before `--`. (2) In internal/weaverengine give Git.AddedPaths, realGit.AddedPaths and addedPaths a ParentBranchFunc parameter. In addedPaths call the existing resolveParentTips(repo, parentBranch) and pass its tips as exclude; when it returns an error, pass none, so the wider range still applies. (3) Give secretFileCause the same parameter: checkRecordable passes in.ParentBranch and checkStoppedBatch in resume.go passes deps.ParentBranch. (4) Update fakeGit.AddedPaths in run_fixture_test.go and the call in git_test.go. Extend the AddedPaths subtest of git_test.go with a parent branch that adds `.env` and is merged cleanly into the range, and assert that `.env` is not listed while a file the task branch adds is. Update the doc comments of the changed functions."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:45
    summary: "The recipe spec still says the Implementer engine picks its implementer through the removed implementer_setting key, from a closed table."
    fix: "In the Config bullet keep `No row field picks a row's engine from a setting.` and delete the text after it up to the OnDone / OnStuck bullet, that is the sentence from `The Implementer engine does it inside the registry:` through `names from a closed table.` and the sentence `Every choice builds the same row with the same edges.`"
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/stencils/shed/shed-template-driver-guide.md:36
    summary: "The shipped driver guide says a resolved conflicted merge-in is refused by record-batch, a removed verb, and describes a refusal Weaver does not make."
    fix: "Replace line 36 with: `Only a clean merge survives: a merge-in whose conflicts were resolved by hand, made after the running attempt reported, fails that attempt.` This follows reconcileReportHead and checkRecordable in internal/weaverengine/record.go, where a commit above the report's head that is no clean parent merge gives a failed attempt."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/loomshed/interruptpolicy.go:22
    summary: "The leftover sweep followed the words webster and merriam, so comments and two runtime texts still describe Webster's Master, its forks, its begin-batch and record-batch verbs, or two implementers."
    fix: "Reword each site for Weaver alone and change no behaviour. (a) internal/loomshed/interruptpolicy.go:18-26: a re-invoked Weave step finds a live attempt by its report path and waits for it, and counts a lost one before it starts the next (resumeStrands in internal/weaverengine/resume.go), so drop the claims that it kills a Master and that every row but Weave avoids a double spawn; keep the one reason that still holds, that Weave is the most expensive row and re-running it is the operator's call. (b) internal/lymdirs/dirs.go:328: the directory holds the plan-conflict record and the last-routed conflict, without `what both implementers share`. (c) internal/preflightshed/doc.go:21: a batcher check of Weaver's batch profile. (d) internal/fabriccli/doc.go:179: the in-flight warning names the Weaver run. (e) internal/shuttleengine/claudeengine/doc.go:441: `a session waiting on a working fork`. (f) In internal/planglyph (doc.go:71, drift.go:23 and 103, handle.go:458 and 528, scope.go:2) and internal/planparser (redundancy.go:2, validate.go:648 and 872) write `when a batch is recorded` or `when a batch begins` for record-batch and begin-batch. (g) internal/batcher (batcher.go:14, estimate.go:102-112, 271 and 276): describe the session that builds the batch, not a fork or its orchestrating session. (h) Runtime texts: in internal/runplan/conflict.go:152 write `# Plan conflict at the start of batch %02d` and change the same heading in the fixture at internal/shedadapters/weaver_test.go:110; in internal/planglyph/handle.go:618 write `but the batch's delta matched only %d`. No reader of the old heading was found besides that fixture."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/run.go:564
    summary: "When an attempt committed a secret file and its strand also fails to stop, the stuck reason names only the failed stop, so the parent is not told of the secret."
    fix: "In runBatch, in the `if stopErr != nil` block, join out.Cause for the secret outcome too: change the condition `out.Outcome == outcomeNeedsParent` to `out.Outcome == outcomeNeedsParent || out.Outcome == outcomeSecretFile`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/record.go:154
    summary: "A finished attempt that committed a secret file and also left an uncommitted path, or reported a wrong head, starts another attempt instead of stopping the row for the parent."
    fix: "In checkRecordable run the secret file check first, as checkStoppedBatch in resume.go already does: read the worktree's HEAD with git.HeadSHA(in.Geom.WorktreeRoot), call secretFileCause from in.Record.StartSHA to it, and return outcomeSecretFile on a hit, before checkCleanTree and reconcileReportHead. Remove the later call. Correct the order in the endAttempt comment at record.go:82-85 and in internal/weaverengine/doc.go:52. Apply it with F1, since HEAD may hold a clean parent merge above the report's head."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/batcher/estimate.go:87
    summary: "StartBase and the base parameter of Batcher.Batch were filled with a value only by Webster and its calibration tool; every remaining production caller passes the zero value."
    fix: "Delete type StartBase and its context method, and the base parameter from Batcher.Batch and its cost, dag and identity implementations, dagBatcher.peakOf, breakdownOf, startContext and peakAccumulator.start; startContext then returns w.Orientation + float64(position-1)*w.BatchGrowth. Drop the argument at internal/runplan/pending.go:27 and 71 and internal/weaverengine/resume.go:477, and in the test batchers of internal/runplan/pending_test.go and internal/weaverengine/run_fixture_test.go. In internal/batcher's tests drop the argument and the case that prices StartBase{Lines: 100, Fixed: 1000} (estimate_test.go:186-187). Then remove the bullet about the empty start base from `## Found and left alone` in _lym/landing/summary.md."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:59
    summary: "The change description says only that the slowest tests were not run, and names none of the ten changed tests the writer's last passing call left out."
    fix: "Replace `The slowest tests were not run, and neither was a real plan with Weaver on this version.` with text that names them: in cmd/lym TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker (`lym gate test --tier 0 ./cmd/lym -- -run '<names>'`), TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain and TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt (`--tier 1 ./cmd/lym`), in internal/loomcli TestIntegrationParkedRun_DownWaitsForTheMarkThenResumeReopens (`--tier 2 ./internal/loomcli`) and in internal/standalonegeom TestNaming_StandaloneStrandIsShortnameAndRoleWithNoParent (`--tier 2 ./internal/standalonegeom`). Say that they were left out of the full run and passed when run by themselves. All ten passed in this review on the reviewed tree; run them again after the fixes before saying so. Keep the statement that no real plan was run with Weaver on this version."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:12
    summary: "The change description says ParseVerifyFailures moved to internal/runplan, where it already was, and leaves out that a weaver.yaml naming the old gate key is refused."
    fix: "In `What Weaver used from the removed packages moved` drop the clause that ParseVerifyFailures moved, and say that the landing and the failure trace now call `ParseVerifyFailures` in `internal/runplan` directly instead of through the removed packages. In `## What a user of an existing hub sees`, after the gate key bullet, add: `A weaver.yaml whose verify_gate still says webster is refused, and the message names weave; reconcile does not change that value.`"
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/weaverengine/gitreads.go:27
    summary: "Seven error texts lost the space after the weaver prefix when they moved."
    fix: "Write `weaver: ` with a space in the error texts at lines 27, 132, 140, 144, 177, 191 and 211."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomengine/prompt_test.go:27
    summary: "newMinimalStencilsDir still removes two orchestrator directive stencils this change deleted."
    fix: "Delete the arguments `pattern-directive-orchestrator` and `friction-directive-orchestrator` from the stencilkit.Remove call."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/weaverengine/template.yaml:6
    summary: "The verify_gate comment has one space before it where every other line of the template has two."
    fix: "Write `verify_gate: weave  # gate key of the plan-level verify Weaver's Done rests on`."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-shed-recipe-registry.md:11
    summary: "The edit removed the blank line before the Setting lookup heading."
    fix: "Insert a blank line between the paragraph ending in `reached through Lookup.` and `### Setting lookup`."
---

The removal does what the record asks.
The three packages, the command and the choice are gone, Weaver has the secret file check, and a hub's old gate tiers follow the renamed key.
No finding blocks.

Tests run in this review, all on the reviewed tree and all passing:

- tier 0 of `internal/weaverengine`, `internal/runplan`, `internal/gateslot`, `internal/configreg`, `internal/configsync` and `internal/loomengine`;
- the ten changed tests listed as unrun, in tiers 0, 1 and 2.

Not read in full: some large diff pieces, mostly removed Webster bodies and test tails, and parts of `internal/loomcli`, `internal/loomshed` and `internal/shedrecipe`.
The `Loosened-Check:` lines were read, but not each one was traced to its removed assertion.

### [MEDIUM] A parent merge makes the secret check blame the batch

**Location:** `internal/weaverengine/record.go:235`

**Issue:** `AddedFilesInCommits` lists every commit reachable from the head and not from the start.
A clean parent merge inside that range brings in the parent's own commits, and Weaver otherwise accepts such a merge.
If one of them added a path the patterns match, the row stops with "the batch's commits add a secret file" and asks the parent to take those commits out of the task branch's history.
The record's rule is about "a batch whose commits add a path".
Webster read the same range, so the move is faithful, but the result is wrong.

### [MEDIUM] The recipe spec still describes the choice of implementer

**Location:** `contracts/specs/shed-recipe-spec.md:45`

**Issue:** The spec says the engine builds the row "with the implementer its `implementer_setting` key's `module.key` setting names from a closed table".
The record removes the setting and every mention in shipped texts.

### [MEDIUM] The driver guide names a verb that no longer exists

**Location:** `contracts/stencils/shed/shed-template-driver-guide.md:36`

**Issue:** A driver repairing a run is told that a resolved merge-in "is refused by record-batch until HEAD returns to the batch report's `head_sha`".
Weaver has no such verb and does not wait for HEAD to return: it fails the attempt.

### [LOW] Webster's vocabulary survives where its name does not

**Location:** `internal/loomshed/interruptpolicy.go:22`

**Issue:** The comment there justifies the handback policy by a reclaim that "kills the in-flight Master", which Weaver does not do.
The `fix` lists the other sites, among them the heading of the plan-conflict record and one blocking finding's text, which agents read.

### [LOW] A failed strand stop hides the secret file

**Location:** `internal/weaverengine/run.go:564`

**Issue:** Only a needs-parent attempt has its cause joined to the failed stop.
The secret stays in the attempt's record and is named at the next re-entry, but the parent learns of it one stop late.

### [LOW] Uncommitted leftovers put off the stop on a secret

**Location:** `internal/weaverengine/record.go:154`

**Issue:** The clean-tree and head checks return a failed attempt before the secret check runs, so the next model starts over a secret that no attempt can take back.
The batch is never recorded with the secret, because a later attempt or the re-entry finds it.

### [LOW] The batchifier keeps a start base only Webster filled

**Location:** `internal/batcher/estimate.go:87`

**Issue:** At the base commit only `internal/websterengine/merriambase.go` and the deleted calibration tool built a non-zero `StartBase` in production.
The record asks to remove from `internal/batcher` what nothing but Webster called.
The change description lists it as left alone, but gives no reason.

### [LOW] The change description does not name the unrun tests

**Location:** `_lym/landing/summary.md:59`

**Issue:** The rubric asks for each changed test left unrun by name.
The description says "The slowest tests were not run", and six of the ten are tier 0 tests.

### [LOW] Two statements in the change description do not match the diff

**Location:** `_lym/landing/summary.md:12`

**Issue:** `ParseVerifyFailures` was already in `internal/runplan/verifyparse.go` at the base commit; its callers and its test moved.
The section for users of an existing hub says the hub keeps its tiers, but not that `verify_gate: webster` in `weaver.yaml` is refused until someone edits it.

### [NIT] Error texts without a space after the prefix

**Location:** `internal/weaverengine/gitreads.go:27`

**Issue:** Texts such as `weaver:head sha in` reach the stuck reason, and the rest of the package writes `weaver: `.

### [NIT] A test helper removes stencils that are gone

**Location:** `internal/loomengine/prompt_test.go:27`

**Issue:** `stencilkit.Remove` ignores a missing file, so the two stale names pass unnoticed.

### [NIT] Comment spacing in Weaver's config template

**Location:** `internal/weaverengine/template.yaml:6`

**Issue:** The line has one space before its comment, and the others have two.

### [NIT] Missing blank line before a heading

**Location:** `pattern/PATTERN-shed-recipe-registry.md:11`

**Issue:** The heading now follows the paragraph directly.

## Rejected

- `lym gate test --main-packages` has no prompt that renders it any more (code-affected-set 6): it is a public flag of the gate command, and the record asks for no change to how the gates behave.
- `docs/logging-inventory.md` still names Webster (code-scope 5): it is a dated measurement of recorded logs, and the change description accounts for that kind of text.
- `internal/loomshed/interruptpolicy.go` as a MEDIUM of its own (code-affected-set 3): merged into F4, since only the comment is wrong and the policy is unchanged.
