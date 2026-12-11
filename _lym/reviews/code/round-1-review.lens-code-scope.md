```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the Goal points of the decision record, which is the answer key alone.

**Decisions.** The record has no `Added after Discussion` entries, so the Goal's four points are the whole list:
- **G1 (#436):** `lym weaver reset` records a transition naming the start commit, so the resume after it passes the `code_tip` check.
- **G2 (#437):** the re-entry after a settled needs-parent stop tells the attempt which step the parent took, such as the drift amendments since the stop. The attempt lets the gate run before it reports `NEEDS_PARENT` again.
- **G3a (#441):** when a worker's report says a drift is intended and names the cells, Weaver stops re-prompting and hands the stop to the parent.
- **G3b (#441):** a re-step of a Weave row stopped on a drift awaiting an amend refuses at once, with the amend as its way forward.

**Changes and what they trace to:**
- **C1** traces to G1. It is the reset Commit seam with the `Run-Transition` trailer (`internal/weavercli/wiring.go:117-120`), plus the `weavercli/doc.go` line, the `reset.go` help text, the `ResetDeps.Commit` doc and the trailer assertions in `wiring_integration_test.go`.
- **C2** traces to G2 and G3b. It is `weaverDriftAmendments` (`internal/loomcli/driftwiring.go:489-508`), `RunDeps.DriftAmendments` and `RunDeps.driftAmendments`, and the `DriftAmendments` wiring in `loomcli/wiring.go`.
- **C3** is forced by C2. It folds the `ParentBranch` closure in `internal/loomcli/wiring.go:898-899` to one line, and lowers the `cmd/lym/filelength_test.go` ratchet from 1668 to 1667. A ratcheted file may only shrink under PATTERN-file-length, and the summary names this reason.
- **C4** traces to G2. It is `parentStepDigest`, `parentStepGateRule`, the `outcomeNeedsParent` case of `runBatch`, and the stencil's new "Why this attempt exists" wording (`weaver-template-batch.md:65-66`).
- **C5** traces to G3a. It is `batchGateSpec` and `driftGateHandedToParent` (`internal/weaverengine/strand.go:545-578`), `RunDeps.DriftGate`, `deps.DriftGate = gateDrift` with its doc line in `shedrecipe/entries_weaver.go`, the stencil's drift paragraph (`weaver-template-batch.md:155-157`) and the first `weaverengine/doc.go` addition.
- **C6** traces to G3b. It is `attemptVerdict.DriftGateFailed`, `entryFailed`, `AttemptState.DriftGateFailed` (set in `endAttempt`), the two new `StopRecord` fields, `markNeedsParentStop` (wired in `runBatch`'s stop closure and in `judgeOpenBatch`), the refusal in `reenter` (`resume.go:387-396`) and the second `doc.go` addition.
- **C7** is forced by C4 to C6. It is the two new `TestRun_Reentry` subtests and the header of `reentry_test.go`.

**Decisions and the changes that build them:**
- G1 is built by C1.
- G2 is built by C2 and C4. Its second half, that the attempt lets the gate run first, is built only as prompt text (`parentStepGateRule`, `run.go:410-412`). The summary records that choice. I trace it as built and raise no scope finding; whether prompt text is enough belongs to the correctness lens and the handler.
- G3a is built by C5, under a wider condition than asked (finding 1).
- G3b is built by C2 and C6, under the same wider condition (finding 1).

No change is unrequested scope, and every decision has a change that builds it.

**Findings**

1. MEDIUM, class `scope`, at `internal/weaverengine/strand.go:565-578` (`driftGateHandedToParent`) and `internal/weaverengine/run.go:470-473` (`markNeedsParentStop`).
   - **Summary:** the drift handoff and the refused re-step apply to any `NEEDS_PARENT` report while the drift entry fails. G3a asks for this only "when a worker's report says a drift is intended and names the cells".
   - **Evidence:** `strand.go:572` checks only `report.Status != runplan.ReportStatusNeedsParent` and never reads `report.Need`. `classifyAttempt` at `strand.go:607` sets `DriftGateFailed` from `entryFailed` alone. `run.go:472` copies that into `stop.AwaitsDriftAmend`.
   - **Effect:** a worker can ask the parent for some other step, such as a plan change or a decision, while a drift it does not intend still fails. That attempt still ends with no re-prompt, and its re-entry is then refused until a drift amendment is recorded (`resume.go:393-395`). The only way forward the refusal names is `lym drift amend`, so a parent that settles the real need by another step cannot re-enter the row.
   - **Fix:** limit the handoff and the `AwaitsDriftAmend` mark to a report whose need names the drift as intended, as G3a's condition asks. Otherwise, take the wider behaviour to the parent for a ruling.

I made no tool calls and created no throwaway repositories.
