---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Made the proposed change and also made parentStepDigest list no amendment while the count is unread. The proposal clears the flag only for a stop that awaits an amendment, so any other needs-parent stop with a failed read would still list older amendments as recorded since the stop."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed line says the failure goes to the parent under any NEEDS_PARENT report, which F2 makes false. The line says it goes there under a report asking for a drift amendment."
  - id: F7
    disposition: fixed
---

## Changes

- F1 (`88b8739e3`): the drift paragraph of `weaver-template-batch.md` asks for a rewrite of the report as `NEEDS_PARENT`, also where the finding says only to leave the change.
  The report section allows that one rewrite.
  The optional `Reprompt` on the wrapped entry was not added.
- F2, F4 (`01a521673`): `asksForDriftAmend` gates both the terminal hand-off and `DriftGateFailed`, and a `pass_on_cap` drift entry is left unwrapped.
- F3 (`01a521673`): `StopRecord.DriftAmendmentsUnread` is set on a failed read.
  The first re-entry of an awaiting stop stores the count it reads and refuses.
- F5 (`01a521673`): the refusal moved into `checkDriftAmended`, which `reenter` calls before the partition mapping and the baseline restamp.
- F7 (`01a521673`): the re-entry subtest wants the need and the amendment only. The commit carries a `Loosened-Check` trailer.
- F6 (`29e773573`): the doc line of `weaverEntry`.
- Self-check (`8a5f399cb`): the docs of `RunDeps.DriftGate` and `StopRecord.DriftAmendments`.

`lym gate test ./internal/weaverengine ./internal/shedrecipe ./contracts/...` passed after the last edit: 1288 passed, 0 failed, 2 skipped.
`lym loom lint-comments` was clean.
No test was added for F3, F4 or F5, which are not coverage gaps.

Red check, `lym gate test --tier 0 ./internal/weaverengine -- -run TestRun_Reentry`, with three breaks that were then restored (`git diff` empty):

- `DriftGateFailureEndsTheAttemptWithNoRepromptOnceTheReportAsksTheParent` failed: the hand-off keyed on the status alone returned a terminal result for another step.
- `NeedsParentStartsOnTheAskingRungAndNeverRecordsDoneWithNoSpawn` failed: `DriftGateFailed` without the need condition refused the re-step.
- `NeedsParentOverAFailingDriftGateRefusesTheReStepUntilTheParentAmendsThenTellsTheAttempt` failed: the digest without the need lacked it in the prompt.

## Self-check

- fix-code-consistency, MEDIUM, `RunDeps.DriftGate` doc stated the old hand-off condition: fixed.
- fix-code-consistency, LOW, `StopRecord.DriftAmendments` doc omitted the count taken at re-entry: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
