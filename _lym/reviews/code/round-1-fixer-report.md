---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "As proposed, and also: a merge that moves the tree but leaves it short of the same cost baselines now stops for the parent too, and the Need says to merge the local parent branch, since the gate's merge takes the upstream tip."
  - id: F3
    disposition: fixed-differently
    reason: "The head_sha is kept only when the session committed nothing since it wrote the report, not merely nothing after the re-prompt: a commit made under an earlier re-prompt would otherwise leave a head that reconcileReportHead refuses."
  - id: F4
    disposition: fixed
---

## What changed

- **F1:** the `CallRefusedByTheHost`, `ResourceShortage` and `LintStep` rows of `TestRun` are gone.
  The refused call and the lint step run the real `gatecli.RunGate` over the prime of a hub with no tier,
  in the existing tier1 test, renamed from `TestRunVerify_MergesTheParentForItsCostBaselines` to `TestRunVerify_OverARealHub`.
  The fixture hub needs `scoper: go`, or the comments lint reads no file.
  `TestFailedRunLabel`'s `ShortageTwice` row now reads the closing line back with `gateslot.FailedRuns`.
  The budget line a remaining `TestRun` case fed in is now built by `gateslot.BudgetLine`.
  `weaverengine` and `gatecli` build together with no import problem.
- **F2:** `batchGateSpec` returns an `unmergedParent` note that `run.go` and `resume.go` pass to `classifyAttempt`.
  The batch prompt stencil says that the run stops for the parent when the merge cannot be made.
- **F3:** the re-prompt in `reportAfterMerge` says when to keep `head_sha` and when to read it anew, and to drop `need`.
- **F4:** `unfixableCause` returns no cause when the output names a failing test.
  No test was added.
- **Change description:** updated for F2, F4 and the renamed test; `lym loom validate-description` passes.
- **Cost baseline:** `lym gate baseline raise github.com/Knatte18/loomyard/internal/weaverengine` was recorded.
  Tier1 failed on CPU seconds, 7.1 against an allowance of 6.9, after the in-process gate runs F1 asks for.

Red checks, each failing with its code broken and then restored:

- `TestRunVerify_OverARealHub`, refused call: with the ended-call branch of `unfixableCause` removed, the verify did not halt.
- `TestRunVerify_OverARealHub`, lint step: with `failedStep` returning the step without its findings, the wanted text was missing.
- `TestRunVerify_OverARealHub`, conflict step: with the new branch of `classifyAttempt` disabled, the end was `failed`.
- `TestFailedRunLabel/ShortageTwice`: with `FailedRuns` splitting on a `;` inside parentheses, the new assertion failed.

No test covers the merge that moves the tree and stays short of a baseline, nor F4.
A step for the first put the package past its process allowance, and a break there costs one extra attempt.

## Self-check

- `fix-code-consistency`, MEDIUM, budget line still hand-written in `run_test.go`: fixed.
- `fix-code-consistency`, LOW, change description named the old test: fixed.
- `fix-code-consistency`, LOW, batch stencil said the parent never merges: fixed.
- `fix-code-consistency`, LOW, report-fields fragment says `head_sha` is HEAD: disputed, every fix worse.
  The fragment describes a report written of the session's own accord,
  and the re-prompt states its own exception in full (`internal/weaverengine/strand.go`, `reportAfterMerge`);
  repeating it in the fragment would put the exception before every session, most of which never see that re-prompt.
- `fix-code-correctness`, LOW, `head_sha` kept after commits made since the report: fixed.
- `fix-proposal`, LOW, `Need` asked for a merge apparently just done: fixed, it names the local parent branch.
- `fix-proposal`, LOW, moved merge still behind climbed a rung: fixed.

## Disputed

None among the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
