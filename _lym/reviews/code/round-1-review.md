---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/loomcli/decision.go:1123
    summary: "The new refusal when the plan's Create targets cannot be read names a retry as its way forward, which cannot clear a plan that does not parse, and no test reaches it (PATTERN-refusal-way-forward)."
    fix: "In planCreateTargetsReader (decision.go:1325), handle the ParsePlan error as planApprovedReader does at decision.go:1003-1010: return an *fs.PathError as is, and wrap any other parse error as fmt.Errorf(\"%w: %s\", errPlanUnparsed, err). In decisionVerb at decision.go:1123-1126, switch on the error: for errors.Is(err, errPlanUnparsed) refuse with \"%s; %s\" and decisionWayPlanUnparsed, and keep decisionWayRetry for any other error. In decision_test.go, add a createTargetsErr error field to decisionFake, return it from the createTargets seam at decision_test.go:394, and add a TestDecisionVerb_Refusals row. The row sets in.dropsCreate and createTargetsErr = fmt.Errorf(\"%w: bad card\", errPlanUnparsed), and asserts the refusal text and the decisionWayPlanUnparsed way forward. That row needs package-internal access to errPlanUnparsed, which decision_test.go already has, since it builds decisionDeps directly."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/websterengine/runlevel.go:1220
    summary: "The run-entry dead-end refusal's new recover-batch way forward is reached by no test (PATTERN-refusal-way-forward). It also promises that a drop records the batch done where recover-batch will not re-check: HEAD moved since the failure, or a finding no drop clears."
    fix: "Reword the recheckable branch at runlevel.go:1221 so it promises only what RecheckFailedBatch does, for example: \"`lym webster recover-batch %d` re-runs its done-checks without spending a recovery while HEAD is still the commit it failed at, and records it done once they pass, as when a parent decision drops a Create target that failed them; or %s\". Then add a row to the dead-end test in runlevel_test.go (the one asserting the dead-end text near runlevel_test.go:200-218). The row builds an exhausted failed batch through a real record-batch done-check failure, so DoneCheckReport is set by failCardNotDone and not by hand, then asserts the full refusal text, way forward included. Unverified: the exact helper that test uses to build its state, since I did not read runlevel_test.go."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/webstercli/recoverbatch.go:256
    summary: "The re-check can rewrite the plan and restamp the fingerprint in st (BindHandles, RestampFingerprint) before PostBatchChecks or BatchDepartures returns an error other than not-done. The CLI then returns without saving, so the next verb refuses with a plan-edit error."
    fix: "In the recover-batch RunE, capture fingerprintBefore := st.PlanFingerprint before calling websterengine.RecheckFailedBatch. On the branch where err != nil && !refailed, call persistPlanFingerprintRebaseline(c.geom, st, fingerprintBefore) (webstercli/cli.go:383) before writing the refusal, as the recovery terminal path does at recoverbatch.go:384-390. When that save fails, join its error to the refusal message."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/recheckbatch.go:135
    summary: The re-check compares HEAD only. The done-check reads the worktree, so an uncommitted or untracked file can make the checks pass, and the batch is recorded done at a HEAD that lacks the file.
    fix: "In RecheckFailedBatch, after the head comparison at recheckbatch.go:135-137, call deps.Geom.git().Dirty(deps.Geom.WorktreeRoot); return the error when it fails, and return nil, nil, nil when the tree is dirty, so the call goes on to the recovery spawn. Extend the doc comment's not-applicable list with a dirty worktree. Add a DirtyWorktree row to TestRecheckFailedBatch_OtherFailuresAreLeftToTheRecovery that sets the fixture git fake's isDirty (gitfake_test.go:251). Unverified: how the record fixture exposes its fakeGit for that field."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/websterengine/batchfail.go:159
    summary: "A signature change reported by an attempt whose batch then fails is lost. failBatch writes the failed digest without SignatureChanges, and recoverSpawn carries no earlier attempt's changes, so a recovered batch's digest, progress lines and Master summary never list it."
    fix: "In failBatch, take report.SignatureChanges from the report it already parses at batchfail.go:108 (and, for a batch already terminal, from in.Batch.Digest.SignatureChanges, as renames and batchGate are kept), and set it on the failed Digest. Add an EarlierSignatureChanges []ReportSignatureChange field (json earlierSignatureChanges, omitempty) to BatchState in runplan/state.go. Fill it in recoverSpawn from prior's earlier list plus prior.Digest.SignatureChanges, leaving out a waiting digest as recordedRenames does. In PersistRecoveryTerminal and RecheckFailedBatch, set digest.SignatureChanges to the earlier list followed by the attempt's own, keeping one entry per target with the later one winning. Add a recovery-path test asserting the merged list. Update the summary.md design-decision bullet that says earlier attempts' entries are not merged."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/websterengine/beginbatch.go:193
    summary: "The amended entry asks that later batches read signature_changes, but only the immediately next batch receives them: predecessorDigestLine renders batches[idx-1] alone. The change description's claim that later batches stop trusting the declaration overstates this."
    fix: "In predecessorDigestLine, after rendering the previous batch's digest line, gather the SignatureChanges of every batch before idx in execution order whose record has a digest, other than the previous batch, and append them as ' earlier signature changes=' + signatureChangesText(...) when any exist. Add a TestRenderBatchLists-style or begin-batch prompt test asserting that a change two batches back reaches the line. In _lym/landing/summary.md, change 'Later batches and the review then stop trusting' to match what the code delivers once fixed."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/weaver/weaver-template-batch.md:175
    summary: "Weaver's stencil tells the agent that later batches and the run's review read signature_changes, but no Weaver code reads it: JournalEntry renders only journal and reads, and the verify and summary path renders deviations and departures alone."
    fix: "In internal/weaverengine/journal.go#JournalEntry, render report.SignatureChanges as one line per change ('signature change: <target>: <declared> -> <built> (<reason>)', each field collapsed onto one line), so later Weaver batches read it. In internal/weaverengine/verify.go where Deviations and Departures are rendered (near verify.go:377-380), render the digest's SignatureChanges the same way, with a test for each. Unverified: the exact shape of those two functions, which I did not read; the lens read journal.go:35-53 and verify.go:377-380."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-body-implementer.md:67
    summary: "The new baseline rule has a fork stop with NEEDS_PARENT so the parent provides a checkout of the old code. Master resumes a fork's NEEDS_PARENT by re-forking it with the same prompt and never passes the parent's reply, so the re-forked implementer learns of no checkout and stops again."
    fix: "Reword the stop's last clause in webster-body-implementer.md:67 so the parent's step leaves its result where a resumed implementer reads it, without a message. For example: 'stop and report NEEDS_PARENT naming the capture and the commit it needs, so your parent takes those values from a run at that commit and amends the card to carry them'. Make the matching change in weaver-template-batch.md at the new third line of step 3."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "Merge danger calls the door two-way, but the diff changes record formats another binary reads: state.json gains doneCheckReport and digest signature_changes, and the batch report gains signature_changes. The blast radius 'webster' leaves out the loom decision verb and Weaver's report parsing, which the diff also changes."
    fix: "In the ## Merge danger section of _lym/landing/summary.md, set '**Door:** one-way' and '**Blast radius:** loom'. The one word covers the run's decision verb and its Webster and Weaver segments."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/webstercli/recoverbatch.go:254
    summary: "The CLI's re-check outcomes have no test. Uncovered: the done envelope with rechecked true, the state save and fabric sync on a re-check and on a re-fail, a re-check error refusing before the spawn, and recheckWarnings joined to the result."
    fix: "Add a webstercli test (in the existing recover-batch CLI test file) that drives recover-batch over a batch failed on a done-check with a matching drop recorded. It asserts the ok envelope's status done and rechecked true, and that state.json records the batch done with recoveries unchanged. Add a second row with a misspelled drop, asserting the batch is re-failed and saved before the spawn path runs. Unverified: which CLI harness the existing recover-batch tests use to stand in for the strand starter and fabric sync."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/websterengine/recoverbatch.go:671
    summary: "The reasons lastFailureClause adds to the recovery_exhausted refusal are asserted by no test. The existing exhausted tests check only errors.Is."
    fix: "Add a row to the recover-batch exhausted test (recoverbatch_test.go near 1525) whose prior record is failed with known Digest.Reasons. Assert the full refusal text, including ', and its last attempt failed: <reasons>' and the exhausted way forward. Add a second assertion that a dead prior record carries no clause."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/recheckbatch.go:135
    summary: "record-batch tolerates a parent merge-in and records the failure at the report's head, behind HEAD. Requiring exact equality means the re-check never applies after such a merge-in, although every way forward offers it."
    fix: "Replace the equality test at recheckbatch.go:135-137 with reconcileReportHead(deps.Geom.git(), deps.Geom.WorktreeRoot, bs.Digest.HeadSHA, ..., deps.ParentBranch, number) (gitwrap.go:91). Treat a returned error as not applicable (return nil, nil, nil), and carry its warning into the returned warnings. Add a test row with only a merge commit between the failed head and HEAD."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/webstercli/recoverbatch.go:284
    summary: "When the re-check re-fails the batch and the spawn then refuses with anything but recovery_exhausted, or RecoverAwait fails, the envelope carries only that error. The re-fail's new findings, unmatched-drop reasons included, and recheckWarnings never reach the caller."
    fix: "Keep the re-check's error in its own variable (recheckErr) instead of reusing err. On the spawn-error branch, when refailed, wrap the spawn error as fmt.Errorf(\"%w; the re-check at HEAD failed the batch again first: %v\", err, recheckErr) before the sentinel switch. Pass recheckWarnings through ownerlessRunWarnings into the ErrFields map, and into the RecoverAwait error path at line 343."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runplan/report.go:327
    summary: "On the second decode, quotePlainFreeText also rewrites a need-, reason- or holds-shaped line inside a journal block scalar, and it folds a trailing ' # comment' into the value. The report then parses with changed text."
    fix: "In quotePlainFreeText, track block scalars: once a line's value is | or > (optionally with a chomping indicator), skip every following line indented deeper than that key until the indentation drops back. Leave unmatched any value holding ' #'. Add rows to TestParseReport_ReadsAPlainFreeTextValueHoldingAColon: a journal block holding 'reason: a: b' keeps that text verbatim, and the second decode is still taken only for the broken need line."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runplan/report.go:322
    summary: "The colon repair covers only need, journal, reason and holds. A signature_changes declared or built value holding ': ' (a Python signature such as def f(x: int) -> str) is still refused, and neither stencil asks for those two fields quoted."
    fix: "Add declared and built to the key alternation in plainFreeTextLine, and name them in the file header's field list and in ParseReport's doc. Add declared and built to the quoting sentence in webster-body-implementer.md (the 'Write `need`, each `reason`…' line) and in weaver-template-batch.md. Add a test row whose built value holds ': '."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/doc.go:226
    summary: "The package doc's Digest persistence paragraph still says nothing re-Distills a report, which RecheckFailedBatch now does. The Fork-return contract paragraph omits signature_changes."
    fix: "At doc.go:226, change 'nothing re-Distills a report' to say that only the recover-batch re-check of a batch failed on its done-checks re-Distills its archived report. In the Fork-return contract paragraph (doc.go:38-49), add a sentence that a fork lists each target built with another signature than its card declared under signature_changes, informational like renames."
  - id: F17
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/decision.go:1325
    summary: "The production reader planCreateTargetsReader is never exercised: the absent overview giving found false, and a parse failure, have no test."
    fix: "Add a test in loomcli that writes a plan through internal/testkit/plankit into a temp anchor and calls planCreateTargetsReader. It asserts the Create targets with their card ids, found false for an anchor without an overview, and errPlanUnparsed (after F1) for a malformed card file. Unverified: the plankit helper names, which I did not read."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/beginbatch.go:177
    summary: "No test pins the ' signature changes=' segment digestSummaryLine adds to the next batch's digest line."
    fix: "Add a row to the test that asserts digestSummaryLine or predecessorDigestLine output (grep beginbatch_test.go for 'pattern departures='). Give it a digest with one ReportSignatureChange holding a multi-line reason, and assert the exact line, ' signature changes=<target>: <declared> -> <built> (<reason on one line>)' included."
  - id: F19
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/recheckbatch_test.go:291
    summary: "The FailedOnAnotherFinding row blanks DoneCheckReport by hand, so failBatch's clearing at batchfail.go:158 is unpinned. The Uncheckable, unrendered-amendment and not-OK-archived-report exclusions have no row."
    fix: "Replace the FailedOnAnotherFinding alter func with a real non-done-check failure on the same record: after the done-check failure, call a failBatch path such as a secret-path or correctness failure, and assert DoneCheckReport is empty. Add rows that set bs.Uncheckable, add an AmendedCard with Rendered false, and overwrite the archived report with a FAILED status, each expecting nil, nil, nil."
---

## Findings

### [BLOCKING] Plan-read refusal in `--drops-create` names the wrong way forward and has no test

**Location:** `internal/loomcli/decision.go:1123`

**Issue:** `dropsUnmatchedRefusal` returns the error from `planCreateTargetsReader` as is, and a plan that does not parse comes back as a plain error.
`decisionVerb` then refuses with `decisionWayRetry`, but a retry cannot clear a parse failure.
The `--amends-plan` path in the same verb tells the two apart through `errPlanUnparsed` and `decisionWayPlanUnparsed` (decision.go:1133).
The refusal is new in a bound module, and no test reaches it: the fake seam always returns a nil error (decision_test.go:394).
A parse failure is no transient raw I/O failure, so `contracts/specs/refusal-spec.md` does not exempt it.

### [BLOCKING] Dead-end refusal's re-check way forward is untested and promises more than the re-check does

**Location:** `internal/websterengine/runlevel.go:1220`

**Issue:** The `recheckable(bs)` branch adds a new way forward to the run-entry dead-end refusal, and no test reaches it: the existing dead-end assertions hold only the old text.
`recheckable` checks neither that HEAD is still the failed head nor that the finding is a droppable Create.
So the text says recover-batch "records it done once a parent decision drops the Create target" in two cases where that cannot happen.
In the first, HEAD has moved: RecheckFailedBatch returns not-applicable and the call refuses as exhausted.
In the second, the failure is a delete-not-done or glyph-rejected finding, which no drop clears.

### [MEDIUM] A re-check error after the plan rewrite loses the fingerprint re-baseline

**Location:** `internal/webstercli/recoverbatch.go:256`

**Issue:** PostBatchChecks runs BindHandles and RestampFingerprint before the scope guard and drift detection.
It can then return an error that is not not-done, and BatchDepartures can fail too.
The CLI saves state only when the re-check passes or re-fails, so the restamp is lost while the plan on disk keeps the rewrite.
The next verb then refuses with a plan-edit error.
The recovery terminal path guards this exact case with `persistPlanFingerprintRebaseline`.

### [MEDIUM] Re-check passes on uncommitted work

**Location:** `internal/websterengine/recheckbatch.go:135`

**Issue:** The focus asked whether the re-check judges a tree that matches what was checked.
It compares only HEAD, and the done-check reads `WorktreeRoot`.
A file left uncommitted therefore makes the batch done at a HEAD that lacks it, and later batches build on that.
record-batch at least warns on a dirty tree (recordbatch.go:555-559); the re-check does neither.

### [MEDIUM] Signature changes of a failed attempt are dropped

**Location:** `internal/websterengine/batchfail.go:159`

**Issue:** `failBatch` builds the failed digest with renames and the batch gate, but not `SignatureChanges`.
`recoverSpawn` carries earlier renames and batch gates into the recovery record, but has no counterpart for signature changes.
A fork that changed a signature and then failed its done-check, as in the run this task comes from, loses the entry, and the recovery's own report usually will not repeat it.
The amended entry asks that later batches and review read the field.

### [MEDIUM] Only the next batch receives signature changes

**Location:** `internal/websterengine/beginbatch.go:193`

**Issue:** `predecessorDigestLine` renders the previous batch's digest alone.
So batch N's signature change reaches batch N+1 and no batch after it, while the goal says later batches read it.
The change description and commit 76f06c2 both claim that later batches stop trusting the card's declaration.

### [MEDIUM] Weaver promises a reader of signature_changes it does not have

**Location:** `contracts/stencils/weaver/weaver-template-batch.md:175`

**Issue:** Weaver's stencil asks the agent to fill the field because later batches and the review read it.
In Weaver, nothing does: `JournalEntry` renders journal and reads, and the verify summary renders deviations and departures, so the field goes no further than the digest.
A grep of `internal/weaverengine` for `SignatureChanges` finds no reader.

### [MEDIUM] Baseline-capture stop asks for a checkout no resumed fork can learn of

**Location:** `contracts/stencils/webster/webster-body-implementer.md:67`

**Issue:** The rule meets issue #343's "stop or escalate".
Its resume path does not work for a fork, though.
Master resumes a fork's NEEDS_PARENT with `begin-batch` and the same fork prompt (webster-template-master.md:154), and the parent's reply is never rendered into it.
A checkout the parent provides therefore stays unknown to the re-forked implementer, and it stops again.

### [MEDIUM] Merge danger door and blast radius

**Location:** `_lym/landing/summary.md`

**Issue:** The final-summary spec makes the door one-way for a record format another binary reads.
The diff adds `doneCheckReport` and `signature_changes` to the run state that fabric syncs, and a new key to the agent-written report contract.
The diff also changes `lym loom decision add` and the report parser Weaver shares, both outside "webster".

### [MEDIUM] CLI re-check outcomes untested

**Location:** `internal/webstercli/recoverbatch.go:254`

**Issue:** The engine-level tests cover RecheckFailedBatch, but no test reaches the verb's new branches.
Untested: the done envelope with `rechecked: true`, the saves and syncs on a re-check and on a re-fail, and the early refusal on a re-check error.

### [MEDIUM] `lastFailureClause` text unasserted

**Location:** `internal/websterengine/recoverbatch.go:671`

**Issue:** The `recovery_exhausted` refusal now names the reasons the batch last failed on, and the reasons are where an unmatched drop is reported.
No test asserts them, so a regression that drops the clause passes.

### [LOW] Re-check never applies after a parent merge-in

**Location:** `internal/websterengine/recheckbatch.go:135`

**Issue:** The failed digest's head is the report head, which record-batch accepts behind HEAD across merge commits.
Exact equality then rejects the re-check for such a batch.

### [LOW] Re-fail details lost when the spawn then refuses

**Location:** `internal/webstercli/recoverbatch.go:284`

**Issue:** Only the exhausted refusal surfaces the re-fail's reasons, through lastFailureClause.
Every other spawn refusal and the RecoverAwait error drop both the re-fail's reasons and `recheckWarnings`.

### [LOW] Colon repair can change text it should leave alone

**Location:** `internal/runplan/report.go:327`

**Issue:** The line regex has no block-scalar context and no comment handling.
Once the first decode fails, a `reason: a: b` line inside a `journal: |` block gains quotes and escapes, and a trailing comment becomes part of the value.

### [LOW] Colon repair misses the new signature fields

**Location:** `internal/runplan/report.go:322`

**Issue:** `declared` and `built` are prose signatures, which often hold `: ` in languages with typed parameters.
Neither the repair nor the stencils' quoting sentence covers them.

### [LOW] Package doc stale on re-Distill and the fork-return contract

**Location:** `internal/websterengine/doc.go:226`

**Issue:** The doc says nothing re-Distills a report, which RecheckFailedBatch now does.
The fork-return contract lists the report's keys without `signature_changes`.

### [LOW] `planCreateTargetsReader` untested

**Location:** `internal/loomcli/decision.go:1325`

**Issue:** The decision tests replace the reader with a fake, so its production branches never run under test.

### [LOW] Next-batch digest line segment unpinned

**Location:** `internal/websterengine/beginbatch.go:177`

**Issue:** No test contains "signature changes=", so the segment that carries the field to the next batch can regress silently.

### [LOW] Re-check exclusions and the field's clearing unpinned

**Location:** `internal/websterengine/recheckbatch_test.go:291`

**Issue:** Removing the clearing at batchfail.go:158 passes every test.
So does dropping the Uncheckable, unrendered-amendment or not-OK-report exclusions from `recheckable` and RecheckFailedBatch.

## Rejected

- A re-check error refusing a spawn that ran before this change (code-correctness 5): those errors are the ones the recovery's own terminal pass raises on the same tree. A transient one names its retry, and a plan or card edit would refuse the recovery's terminal pass anyway. Refusing before a counted recovery is spent is the better order, not a regression.
- No test row for a plain `journal` value holding `: ` (code-tests 8): `journal` shares the one regex alternation the `need`, `reason` and `holds` rows already drive, so it adds no behaviour of its own.
- The commit message of 76f06c2 overstating "later batches" (code-affected-set 5): the defect is F6's, and history is not rewritten. The change description's matching claim is fixed under F6.
