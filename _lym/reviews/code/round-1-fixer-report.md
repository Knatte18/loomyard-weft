---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer-report, code review round 1

Every finding is fixed as proposed, one commit each.
The `lym gate test --guards` calls over the changed packages passed, and `lym loom lint-comments` reports no finding.

## Changes

- **F1** (`bf60a4542`): deleted `CodePerchGate` with its doc comment and the `shedbuild` and `shedengine` imports it alone used in `internal/loomrecipe/recipekeys.go`.
  Removed its paragraph from `internal/loomrecipe/doc.go`, the "code perch gate accessor" subtest from `samplerrecipe_test.go`, and the clause naming it in the file and test comments.
  The "code review perch gate" subtest still pins the entry gate on the Code-Review rows.
- **F2** (`d725d0f7f`): added `TestFinalizeVerify_FailureRecord` to `internal/landingshed/finalize_verify_test.go`, a table over `newFinalizeGateFixture`.
  Its rows: a told trace is copied onto the record, a trace error leaves the trace fields empty, an empty HEAD asks for no trace, and a build failure line writes `build: true` with the blocked tier and no tests.
  Red-checked: removing `failure.Cards = trace.Cards` failed the trace-copy row, and forcing `failure.Build` false failed the build row, both in `verifygate.go`.
- **F3** (`b3d63f42d`): `contracts/specs/shed-recipe-spec.md` now says the `Implementer` row takes `fixer` only on its `guards` element, which also carries `guards` and `attempts`, and that the row takes it out before it builds the implementer and runs the pass at Done.
- **F4** (`70bd7a02f`): extracted `recordGuardsFailure` in `internal/shedrecipe/entries_implementer.go`; `failed` is now true only for `err == nil && !Passed && !Pending && !Terminal`.
  Added `TestRecordGuardsFailure`, a table over a failing, passing, pending and terminal result and a call error.
  Red-checked: restoring the old `err != nil || !result.Passed` failed the call-error, terminal and pending rows.
  The change goes through the extracted helper, since `guardPassWhenDone` builds a real verify gate that a unit test cannot script.
  The notice text in `internal/loomshed/guardpass.go` is unchanged.
- **F5** (`7abfd41ae`): deleted `HaltFixerOverCaps` from `internal/landingshed/handback.go`, and changed `docs/overview.md` to "a spent or failed fixer".
- **F6** (`d8bca08bf`): removed `AlignedTip` from `FixerInputs`, the `aligned_tip` value and its optional entry, and its mentions in the doc comments of `fixer.go`.
  `fixerRun.run` now takes the merged tip alone, and `finalize.go` and `fixerrun_test.go` call it so.
  Dropped `aligned_tip` from the stencil header and from the assertions in `fixer_test.go` and `fixerrun_test.go`.
  The merge record's own `AlignedTip` stays, since the dependency-await code still uses it.
- **F7** (`26845fe0a`): `contracts/specs/landing-fixer-report-spec.md` says `## Parent changes` stays empty, and `escalate` means the fix needs a decision the record does not make.
  The heading stays, as the parser tests and the order the spec gives use it.
- **F8** (`95020064a`): the `darn-guards` row of `pattern/PATTERN-test-speed.md` names Weave's guard pass.
- **F9** (`6093fab76`): deleted the orphaned input-file sentence from `contracts/stencils/loom/loom-rubric-code-review.md`.
- **Self-check C1** (`6672c1c93`): the trace-error row of F2's test returns a non-empty trace with the error, so a copy past the error fails it.
  Red-checked: turning the error branch in `verifygate.go` off failed that row.
- **Self-check C2** (`e7d7b675c`): `FixerEscalate`'s comment in `fixerreport.go` and the escalate halt reason in `fixerrun.go` no longer name a parent change.
  No test pins the old reason string.

## Self-check

- fix-code-correctness, LOW: the trace-error row passed with the defect in place. Fixed as proposed (C1).
- fix-code-consistency, LOW: the escalate verdict's comment and halt reason still named a parent change. Fixed as proposed (C2).
- fix-proposal: no findings.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
