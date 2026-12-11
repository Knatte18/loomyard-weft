---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/weaver/weaver-template-batch.md:155
    summary: The new drift paragraph asks a worker to report NEEDS_PARENT after a drift finding reaches it once its turn ended, but the unchanged report section still says the report is written exactly once and that writing it ends the work, and the default gate re-prompt says to fix every finding, so a worker that first wrote OK is told never to rewrite it and the re-prompts of issue #441 continue.
    fix: "In weaver-template-batch.md, make the new paragraph's last line say to rewrite the report at `{{.report_path}}` with status `NEEDS_PARENT` and a `need` naming `lym drift amend` and each such cell, then end the turn. In the report section, change `exactly once:` so it allows that one rewrite, for example `exactly once, or once more when a drift finding goes to your parent as the paragraph above says:`. Optionally, in internal/weaverengine/strand.go batchGateSpec, also set `entry.Reprompt` on the wrapped drift entry to a re-prompt naming the findings file and the NEEDS_PARENT route. `shuttleengine.GateEntry.Reprompt func(findingsPath string) string` exists at internal/shuttleengine/gate.go:112."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/weaverengine/strand.go#driftGateHandedToParent
    summary: "The terminal hand-off and the stop's AwaitsDriftAmend mark fire on any NEEDS_PARENT report while the drift entry fails. The answer key asks for them only when the report says the drift is intended. A worker asking for another step, such as a plan change, over an unintended drift gets a re-entry refused until a drift amendment, though the parent took a different step."
    fix: "In internal/weaverengine/strand.go, add a named constant `driftAmendStep = \"lym drift amend\"`. In driftGateHandedToParent, turn the result terminal only when `report.Status == runplan.ReportStatusNeedsParent && strings.Contains(report.Need, driftAmendStep)`; `strings` is already imported there. In classifyAttempt's NEEDS_PARENT case, set `DriftGateFailed` to `entryFailed(result.Gate, driftGate) && strings.Contains(report.Need, driftAmendStep)`, so markNeedsParentStop marks only such a stop as awaiting an amendment. The batch stencil already asks for a need naming `lym drift amend`. Extend the first new reentry_test.go subtest, or add a row to it, with a NEEDS_PARENT whose need names another step over a failing drift entry, and assert the re-step is not refused."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/run.go#markNeedsParentStop
    summary: "A failed drift-amendment read at the stop leaves DriftAmendments at 0 while AwaitsDriftAmend is true. A re-entry then passes the refusal on amendments recorded before the stop, and parentStepDigest lists them all as recorded since the stop."
    fix: "Add a `DriftAmendmentsUnread bool` field (json `driftAmendmentsUnread,omitempty`) to StopRecord in internal/weaverengine/state.go, and set it in markNeedsParentStop when the read fails. In reenter's needs-parent branch in internal/weaverengine/resume.go, when the stop is unread, store the count read now in stop.DriftAmendments, clear the flag, save the state and refuse with the same `lym drift amend` way forward. An amendment recorded before that read then needs one more amendment, a cost bounded to the failed-read case. Document the field beside the other two."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/strand.go#batchGateSpec
    summary: A hub may set pass_on_cap on the weaver row's drift entry; the wrapper then returns a Terminal result from a PassOnCap entry, which shuttle's evaluateGate turns into a gate error, so the NEEDS_PARENT attempt is recorded lost and retried instead of stopping for the parent.
    fix: "In batchGateSpec, wrap the entry only when `driftGate != \"\" && entry.Name == driftGate && entry.Gate != nil && !entry.PassOnCap`, and say in the function's doc that a pass_on_cap drift entry is left unchanged."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/resume.go#reenter
    summary: The drift-amend refusal runs after runplan.RestampBaseline, which writes the stored plan baseline into the run directory, and returns without saving state.json, so a refused re-step changes on-disk run files although the doc says the refusal starts nothing and the state's fingerprint is not saved with that baseline.
    fix: "In reenter, check `st.Stop.Kind == stopKindNeedsParent && st.Stop.AwaitsDriftAmend` and refuse before the runplan.MapPartition and runplan.RestampBaseline calls. Move the amendment read and the `len(amendments) <= stop.DriftAmendments` refusal there unchanged, and leave the rest of the needs-parent case returning the batch and rung after the restamp."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/entries_weaver.go:95
    summary: "The new doc line reads \"It names the drift entry, whose failure only the run's parent settles\", which states the hand-off as unconditional. Under an OK report the drift entry still re-prompts the attempt."
    fix: "Replace the line with `// It names the drift entry, whose failure under a NEEDS_PARENT report goes to the run's parent.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/weaverengine/reentry_test.go:287
    summary: "The re-entry subtest asserts static prose: the parentStepGateRule wording \"before you report NEEDS_PARENT again\" and the digest's fixed lead \"stopped on a step only the run's parent can take: \". The rubric's test economy forbids new assertions on static text."
    fix: "In the subtest NeedsParentOverAFailingDriftGateRefusesTheReStepUntilTheParentAmendsThenTellsTheAttempt, change the want list to `[]string{asked.Need, amendments[0]}`, the need and the amendment the digest carries as data. Unverified: that the test still fails once parentStepDigest is broken. It should, since the need appears nowhere else in the prompt, but that was not run."
---

The diff makes the three changes the decision record asks for.
The reset's records commit now carries a `Run-Transition` trailer whose `Warp-SHA` is the start commit (#436).
A re-entered attempt after a needs-parent stop gets a digest naming the need and the drift amendments since the stop (#437).
A NEEDS_PARENT report over a failing drift entry ends the attempt, and the re-step is refused until an amendment is recorded (#441).
No finding is BLOCKING.

### [MEDIUM] The drift paragraph contradicts the stencil's write-once report rule

**Location:** contracts/stencils/weaver/weaver-template-batch.md:155

**Issue:** `driftGateHandedToParent` reads the report already on disk when the gate runs.
A worker gets a drift finding only after it has written its report and ended its turn, so in the case issue #441 describes, the report on disk is OK.
The hand-off then needs the worker to rewrite that report as NEEDS_PARENT.
The report section still says the report is written "exactly once" and that "Writing the report ends your work: end your turn right after it."
The default re-prompt (`internal/shuttleengine/gate.go:237`) says "read it, fix every finding, and end your turn".
A worker that follows those rules keeps its OK report or restores the value, and the re-prompts the issue reports do not stop.

### [MEDIUM] The hand-off and the refused re-step fire on any NEEDS_PARENT over a failing drift

**Location:** internal/weaverengine/strand.go#driftGateHandedToParent

**Issue:** The answer key says the hand-off happens "when a worker's report says a drift is intended and names the cells".
`driftGateHandedToParent` checks only the report's status, and `classifyAttempt` sets `DriftGateFailed` from the drift entry's state alone, so `markNeedsParentStop` marks every such stop as awaiting an amendment.
An attempt that asks for a different step, such as a plan change, while an unintended drift still fails is refused at re-entry until some drift amendment is recorded.
The refusal's only way forward is `lym drift amend`, whatever step the parent took.

### [LOW] A failed amendment read at the stop disarms the refusal

**Location:** internal/weaverengine/run.go#markNeedsParentStop

**Issue:** `AwaitsDriftAmend` is set before the read, and on a read error `DriftAmendments` stays 0.
The error appears only in the cause text.
At the re-entry, `len(amendments) <= 0` is false as soon as the scope holds any amendment from before the stop, so the batch re-runs with no new amendment.
The digest then lists those older amendments as recorded since the stop.

### [LOW] The wrapper makes a pass_on_cap drift entry return a gate error

**Location:** internal/weaverengine/strand.go#batchGateSpec

**Issue:** `gateEntryKeys` lets a row set `pass_on_cap` on any entry.
`evaluateGate` returns the error "returned a terminal result but is pass_on_cap" for a Terminal result from such an entry (`internal/shuttleengine/wait.go`).
The wait then fails, and the attempt is recorded lost instead of stopping for the parent.

### [LOW] The refused re-step writes the plan baseline before it refuses

**Location:** internal/weaverengine/resume.go#reenter

**Issue:** `reenter` runs `MapPartition` and `RestampBaseline` before the needs-parent case.
`RestampBaseline` stores the baseline in the run directory.
The drift-amend refusal then returns without saving `state.json`, so files on disk change on a step whose doc says "The refusal starts nothing".

### [LOW] weaverEntry's new doc line overstates the hand-off

**Location:** internal/shedrecipe/entries_weaver.go:95

**Issue:** The line says only the run's parent settles a failure of the drift entry.
Under an OK report the entry still re-prompts the attempt, and the second new `reentry_test.go` subtest asserts exactly that.

### [LOW] A new test asserts the static wording of the digest

**Location:** internal/weaverengine/reentry_test.go:287

**Issue:** Two of the three wanted substrings are fixed text from `parentStepGateRule` and the digest's format string.
They break on any rewording and pin no behaviour.
The need and the amendment text are the data that show the digest was built from the stop.

## Rejected

- Webster as the Weave implementer gets no drift hand-off (code-affected-set's side note): every point of the answer key names Weaver, so Webster is out of scope.
- The `fix:` subject of commit d1a9bc56f (code-affected-set F3, NIT): `contracts/stencils/weaver/weaver-body-verify-fix.md:38` tells Weaver's verify fixer to commit with the subject `fix: <summary>`, and the repository writes no other commit-message rule.
- Focus 1, an empty run ID in the reset trailer: `shedrun.ResolveRunID(loc, shedrun.SelfRunID)` returns `loc.WorktreeName`, never empty.
  `CommitAnchoredPathsWithTrailers` writes the warp HEAD as `Warp-SHA` after `ResetCode` moved it to the start commit, and the finishing path through `resetOverAbsentState` commits at the same warp HEAD.
  When no record path is present nothing is committed; a full reset always leaves the archived record and the restored plan present.
- Focus 3: `evaluateGate` sets `GateEntryFailed` on the drift line before it records the terminal flag, and the finalize reuses that verdict, so `entryFailed` sees the failure.
  A failing batch gate leaves the drift line `NotReached`, so `DriftGateFailed` stays false.
- Focus 5, the gate rule given only as prompt text: the gate always runs at the attempt's turn end, and a NEEDS_PARENT report's verdict wins over a pass.
  The change description records Go's choice not to reinterpret such a report, and the answer key's "lets the gate run" is an instruction to the attempt, which the digest carries.
  The nil-stop case, which gives `since = 0`, has no producer: every needs-parent outcome passes through the `runBatch` stop closure or `judgeOpenBatch`, and both save the stop.
- The change description's blast radius `weaver`: the new trailer is read only for the same run's code-tip check, so the call holds.
