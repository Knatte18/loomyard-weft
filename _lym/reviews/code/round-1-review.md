---
verdict: APPROVED
findings:
  - id: loosened-checks-name-no-measured-cause
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: "internal/landingshed/finalize_pr_test.go#TestFinalize_PullRequest"
    summary: "The Loosened-Check trailers of both commits give a judgement as the cause, such as 'a config accessor guards no risk', and none names a measured cause. The decision record asks for the removals, and no figure reachable from the branch names their cause."
    fix: "Leave every removal in place and change no test. Defer the finding to the run's parent, who rules on whether the decision record's D2 and D3 stand as the cause of the removals."
  - id: unrun-file-length-test-not-named
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md:69"
    summary: "The diff edits the table TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet reads, and the latest passing verify call did not run that tier0 test in cmd/lym. The change description does not name it among what was not run."
    fix: "Add a bullet under '## To check by hand' in _lym/landing/summary.md saying that TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym was not run by the verify call, with the call that runs it: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'"
  - id: removed-list-denies-kept-cover
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md:29"
    summary: "The section '## What is removed with nothing in its place' lists two behaviours other tests still hold. TestDescribeEntry_HappyPath in internal/shedrecipe/entries_describe_test.go covers the reset of the review record. The RecordDescription steps in internal/beamcli/deps_integration_test.go drive the recording of a beam's description and its forbidden-term refusal."
    fix: "In _lym/landing/summary.md, take the reset of the review record and TestRecordBeamDescription out of the bullets at lines 31 to 33. Add a sentence below the list saying that the reset is still covered by TestDescribeEntry_HappyPath in internal/shedrecipe, with only its unremovable-record error case gone, and that recording a beam's description and its forbidden-term refusal are still covered by internal/beamcli/deps_integration_test.go, with the missing-description and failed-commit cases gone."
  - id: trailer-reasons-misstate-removed-tests
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "_lym/landing/summary.md:29"
    summary: "Two Loosened-Check reasons in commit 1cf6797484c0 do not describe the removed test. TestDescribeReportGate checked the verdict line of the reviewer's report (describeReportGate in internal/landingshed/describereview.go), not a description's findings. TestLoadConfig_NotInitialized checked a message that landingshed's own LoadConfig writes in place of the config loader's (internal/landingshed/config.go:261)."
    fix: "Leave the commit as it is. In the removed list of _lym/landing/summary.md, name the check of the reviewer report's verdict line as removed, and say that the missing-config case checked the wording of LoadConfig's own way forward. State that both go because they guard none of the named risks, and that these reasons replace the ones in the two trailers."
  - id: stand-in-row-names-emptied-wait-file
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "docs/research/no-fake-other-modules/loom-landing.md:103"
    summary: "The diff removes the PauseCovered, VerifyWaitMark and RecordChanges closures from prreview_wait_test.go, but the stand-in row still places its closures there. No test of the package sets VerifyWaitMark any more. The goal asks that a stand-in row this part empties is updated here."
    fix: "In row 103 of docs/research/no-fake-other-modules/loom-landing.md, remove `VerifyWaitMark` from the first cell, and replace `prreview_wait_test.go` with `prreview_test.go` in the second cell, where the MailAgent, PauseCovered and RecordChanges closures stand. In the last cell, drop the words that tie the finished MailAgent work to `prreview_wait_test.go`, and keep the reference to `internal/loomcli/prreview_mail_integration_test.go`."
  - id: session-ends-recording-without-a-user
    severity: LOW
    class: decision
    origin: lens:code-affected-set
    location: "internal/testkit/tmuxrec/scenarios_test.go:131"
    summary: "The diff removes the last test that plays the session-ends recording, and leaves its scenario and testdata/session-ends.json behind. The change description says so, and the decision record limits the part to internal/landingshed."
    fix: "Leave the scenario and its recording in place. Defer their removal to the run's parent."
---

The production move is behaviour-preserving: `namedConfigKeys` leaves out the same keys as the inline choice it replaces,
and its table has a row for each outcome the decision record lists.
The kept pull-request, PR-Review and description rows cover the risks the decision record names for them.
The 819 git calls match the package's `package_costs` rows.
I ran no gate or test.

### [MEDIUM] The loosened checks name no measured cause

**Location:** `internal/landingshed/finalize_pr_test.go#TestFinalize_PullRequest`, and the trailers of `3553e6750` and `1cf679748`

**Issue:** Each `Loosened-Check:` trailer gives a judgement, not a measurement.
The decision record asks for the removals, so the fixer has nothing to revert and no figure to add.

### [MEDIUM] The change description does not name the test left unrun

**Location:** `_lym/landing/summary.md:69`

**Issue:** The ratchet entry for `internal/landingshed/finalize.go` changes to 1406,
but the latest passing verify call did not run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
`wc -l` gives 1406 for the file, so I expect the test to pass, but the description must still say it was not run.

### [LOW] The removed list names behaviour that other tests still hold

**Location:** `_lym/landing/summary.md:29`

**Issue:** The reset of the review record is still covered in `internal/shedrecipe`,
and the recording of a beam's description in `internal/beamcli`.
A reader of the list would take both for uncovered.

### [LOW] Two trailers give a reason that does not fit the removed test

**Location:** `_lym/landing/summary.md:29`

**Issue:** `TestDescribeReportGate` checked the reviewer's report and not a description,
and `TestLoadConfig_NotInitialized` checked text that `landingshed.LoadConfig` writes itself.
The commit cannot be amended, so the change description is where the right reasons can stand.

### [LOW] A stand-in row still points at a file this diff emptied

**Location:** `docs/research/no-fake-other-modules/loom-landing.md:103`

**Issue:** `prreview_wait_test.go` held three of the row's closures at the review base and holds none now.
The remaining ones stand in `prreview_test.go`, and `VerifyWaitMark` is gone from the package's tests.

### [LOW] The `session-ends` recording has lost its last user

**Location:** `internal/testkit/tmuxrec/scenarios_test.go:131`

**Issue:** Only the kit's own scenario table names the recording now.
Removing it lies outside the package the decision record gives this part.

## Rejected

- The wait tests now run in parallel, which no goal point asks for (lens code-scope): the change description states it, the Go testing rules ask for it, and no fix is needed.
- `AnOwnerHaltUnderAMergeParentReopensNothingOnGitHub` does not check the call order (noted by lens code-correctness): the runner skipped an empty `wantOrder` at the review base too, so the diff loosens nothing.
- `AFailingCommitOfTheRecordRemovalIsAnErrorStopWithNoMerge` is gone: the kept row for the opened record drives the same `commitPRRecord` failure through Finalize, and the kept row that closes an open pull request counts the commit of the removal.
- The failed reads of the beam landing record and of the task's commits are gone: a swallowed failure would land past the pull request, but the landing's own gate would still run, so none of the named risks is left open.
- The row that merges an open pull request in a beam run's own record is gone: a break there would close that pull request or land locally, and would lose no work and push nothing wrong.
- The session rows for a stop before the record is dropped and for a failed record write are gone: the decision record keeps only the tree dirtied at the stop in `TestPRReview_Session`, and a break would leave a session running, not a wrong record.
- The local override rows of `TestLoadConfig_InvalidKeys` are gone: layering belongs to the config loader, and `internal/configreg` tests a refused local `landing` key and the list of keys open to the local layer.
- Production grows by 25 lines against the "about ten" of D10: D12 asks for the reason, and the change description gives it.
