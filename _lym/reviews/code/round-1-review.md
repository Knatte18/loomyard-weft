---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/weaverengine/run_test.go:881
    summary: "The new rows CallRefusedByTheHost, ResourceShortage and LintStep hand-write output that internal/gatecli prints, which PATTERN-test-stand-ins forbids a change to add."
    fix: "In internal/weaverengine/run_test.go remove the hand-written gate output of refusedCall, shortRun and the LintStep row. (1) Refused call and lint step: take the log from the real gate in a tier1 test. gatecli.RunGate(ctx, dir, gate, out, stderr, observer) is exported; pass one buffer as out and stderr over a hub from internal/hubforge and use what it holds as rawLog. A gate key the config does not hold gives a real refusal envelope with no run. A key with the comments lint on a hub that declares no tier runs its lints alone and prints the report and the closing line. Put these cases in a tier1 file of the package, since run_test.go is tier0 and a hub fixture is barred there, and extend an existing test rather than adding a top-level one where that is possible. (2) Shortage: drop the row. RunGate fixes the rerun delay at 10 seconds, so the case cannot be driven from this package without a production wait. Keep the label's reading held where the label is written: in internal/gatecli's TestFailedRunLabel, ShortageTwice row, also check that gateslot.FailedRuns over the closing line printFailedRuns writes returns that one label and that it contains gateslot.ShortageNote. Unverified: that an external test of weaverengine can import gatecli with no build or link-guard problem (gatecli imports weaverengine, and cmd/lym's tree-sitter link list may need the package), how the fixture hub's gate config is written for the lint-only key, and that the moved assertions still fail once unfixableCause or failedStep is broken."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/strand.go#batchGateClosure
    summary: "When the batch gate's parent merge conflicts or is refused under an OK report, the attempt counts as failed and climbs the model ladder instead of stopping the row for the parent."
    fix: "Make a baseline merge that did not move the tree a needs-parent end. In internal/weaverengine/strand.go let batchGateClosure record the merge's note when MergeForBaselines returns moved false, in a value batchGateSpec hands back to its two callers, runBatch in run.go and resumeAttempt in resume.go. Pass that value to classifyAttempt. When it is set, the batch gate entry failed and the parsed report's status is not NEEDS_PARENT, return verdictNeedsParent with a Need that says to merge the parent branch into the task branch and quotes the note, and keep Report set. Clear the value at the start of each arrival, so an earlier refusal never outlives a later result. endAttempt and nextAttemptRung then stop the row at once, and docs/overview.md's sentence that a conflicting merge stops the row for the run's parent becomes true for the batch gate. Assert the verdict where the conflict step of TestRunVerify_MergesTheParentForItsCostBaselines already checks the terminal gate result, or as a row of the package's existing attempt-verdict test."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/strand.go#reportAfterMerge
    summary: "The re-prompt asks for the merge commit as head_sha, so the post-batch checks count the parent's changes as the batch's own."
    fix: "In reportAfterMerge change the instruction on head_sha: when the session commits nothing more, it rewrites the status to OK, drops need and keeps the head_sha the report already holds; only when it makes a further commit does it write what `git rev-parse HEAD` then prints. reconcileReportHead in record.go accepts a head below a clean parent merge, so the kept head records the batch over its own commits alone. A commit made on top of the merge still brings the parent's changes into the StartSHA to HeadSHA delta; that remainder is not closed by this change."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/failedstep.go#unfixableCause
    summary: "A verify with real failing tests is halted as a machine shortage, with no fixer and no test named, when the failed run's log merely contains a shortage marker."
    fix: "In unfixableCause, before the shortage return, return an empty cause when runplan.ParseVerifyRun(output, false) holds a failure of kind runplan.FailureKindTest. Such a verify then goes to a fixer with its failing tests named, as it did before this change. This follows faultedOnFarm in internal/gatecli/farmfault.go, which reads a shortage as unjudged only when no test failed. Update the function's comment to say so. Failures of kind package stay a shortage, since a build that could not fork is reported that way."
---

The merge itself works: a clean merge moves the tree, the gate runs again on it, and the record's second item is built.
Four defects remain.
F1 blocks because a listed constraint forbids it, not because the code misbehaves.

I ran the tier0 and tier1 tests of the five changed packages other than `internal/gatecli`: 1393 passed and none failed.
No finding below was reproduced by a test; F2, F3 and F4 are read from the code.

### [BLOCKING] New test rows hand-write another module's output

**Location:** internal/weaverengine/run_test.go:881

**Issue:** `refusedCall`, `shortRun` and the `LintStep` row spell out text that `internal/gatecli` prints: an error envelope, the shortage label in the closing line, and a failure report.
`PATTERN-test-stand-ins` says "A test never hand-writes another module's state, records, config or output" and "No change adds a stand-in this rule forbids."
The `scriptedVerify` fake was there before and is listed for removal, but these rows add new made-up content to it.
The cost is real here: `unfixableCause` and `failedStep` decide on the exact shape of that text, so a change to the label would leave these rows passing.
`shortRun` also repeats the text of `gateslot.ShortageNote` instead of using the constant.

### [MEDIUM] A conflicting parent merge climbs the ladder

**Location:** internal/weaverengine/strand.go#batchGateClosure

**Issue:** The board entry asks to merge the parent, "escalating only on a conflict".
On a conflict the gate fails terminally, but the report says `OK`, because the batch prompt now tells the session to go on as if the call had passed.
`classifyAttempt` therefore returns `verdictFailed`, and `nextAttemptRung` starts a new session on the next rung.
That session has nothing left to build, may not make the merge, and meets the same conflict.
The row stops only once the ladder is spent.
Before this change a session could report `NEEDS_PARENT` for the merge, which stopped the row at once.
`docs/overview.md` states the behaviour the code lacks.
The code-scope and code-affected-set lenses found the same defect.

### [MEDIUM] The rewritten report names the merge commit as the batch's head

**Location:** internal/weaverengine/strand.go#reportAfterMerge

**Issue:** The re-prompt asks for "the head_sha `git rev-parse HEAD` now prints", which is the merge commit.
`checkRecordable` hands that head to `PostBatchChecks`, whose delta runs from the batch's start commit to it and leaves nothing of the merge out.
Files the parent changed can then be listed as the batch's deviations.
If the parent removed a symbol that a later card targets, the batch comes back as failed with `LaterTargetRemovedError`.
An `OK` report written before the merge does not have this problem, since its head lies below the merge.
The code-affected-set lens found the same defect.

### [MEDIUM] A shortage marker hides real test failures

**Location:** internal/weaverengine/failedstep.go#unfixableCause

**Issue:** `failedOnShortage` in `internal/gatecli/tierrun.go` sets the marker when a failed run's whole log contains a text such as "cannot fork", whether or not a test failed.
A test that fails on its own assertion in both runs, beside any output that prints such a text, gets the shortage label.
`unfixableCause` then stops the row and blames the machine, and the stop does not name the failing test.
Before this change the same verify went to a fixer.

## Focus verdicts

- **Batch gate outcomes:** a moved merge, an unmoved one, a merge error and each result of the second run return what the closure's comment says.
  The second run keeps the arrival's attempt number and site and writes its own log.
  A later arrival may merge again, and a resume starts a new closure, as before.
  The end of an attempt whose merge did not happen is F2.
- **Report after the merge:** an `OK` report from before the merge records correctly.
  A `NEEDS_PARENT` or `FAILED` report left unchanged still decides the end, also when the re-prompt budget is spent.
  The rewritten head is F3.
- **Unfixable failures:** a refused scope, a killed gate process, a timeout and a shortage beside another failure all go to a fixer, and a refused call or a shell that cannot start halts.
  A shortage label over failing tests is F4.
  The batch gate still re-prompts its session on a refused call; the record's second item concerns the plan-level verify and its fixers, so this is not a defect.
- **Parsing and length:** `FailedRuns` and `ReportFindings` match what `internal/gatecli` prints, and the failed step and the log path stay in the bounded stop reason.
- **Landing:** `failedWithNoFailingRun` answers as before for every input; an envelope that does not parse never reaches `FindEndedCall`'s own check.
- **Comments, docs and tests:** the overview's sentence on a conflict is wrong for the batch gate until F2 is fixed.
  The other claims I checked match the code.

## Rejected

- `FindEndedCall`'s error branch after `json.Unmarshal` cannot be reached, since `ErrorEnvelopeLine` returns only lines that parse: harmless handling of an error the call returns, and no behaviour depends on it.
- The retry digest after a conflict tells the next session to merge the parent, against the batch prompt: no separate finding, since F2's fix starts no such session.
