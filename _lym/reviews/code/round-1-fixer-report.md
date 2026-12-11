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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commits: `877bcc1de` (review findings), `f74abf59f` (verify-run guard), `9e2872cb0` (self-check findings).

- **F1:** the Implementer and SamplerSession entries wrap their producer in the new `loomshed.WithFormatStepOnDone`.
  The unverified fact holds: the webster commit checks I read compare HEAD only while a batch is being recorded,
  while a verify-gate fix is judged, or in `accept-audit` over pending findings.
  The wrapper runs after the whole webster run has ended.
  A format commit above the last batch head would make `accept-audit` refuse on a re-entered run with pending findings,
  as any later row's commit does; its refusal names the reset.
  The change description's design bullet is corrected.
- **F2:** `Step.Run` puts the original bytes back and unstages them when the HEAD read or the commit fails, or git sees no change.
- **F3:** `FormatStep` returns the notes, and both wrappers post them through `Env.NotifyParent`,
  since `GateResult` has no informational field.
  A gate reached again posts only changed notes.
- **F4:** a `skip` predicate on the `go-format` entry leaves `testdata` files alone.
- **F7, F8:** the two doc sentences.
- **F9:** `ruffTool` picks the venv path by `runtime.GOOS`, and the test's expected note follows it.
- **F10:** the Blast radius line is `run`.
- **Test env:** `envkit.FullEnv` fills `FormatStep`, which its nil-seam check requires.
- **Gate finding:** `TestVerifiedTree_NoOtherVerifyRunCaller` failed on the branch's `verifyrun.Run` call in
  `internal/sourceformat/format.go`.
  The file is added to the test's allowed callers, with a `Loosened-Check` trailer on `f74abf59f`.

Red-checked, each failing with its code broken:

- `TestFormat/GoFileUnderTestdata_IsAFixtureLeftAsItIs`: the testdata file was rewritten.
- `TestFormat/GoFileThatDoesNotParse_IsLeftWithANote`: the note quoted the parser.
- `TestStepRun/AFailedCommit_LeavesTheWorktreeAsItFoundIt`: the file stayed formatted and staged.
- `TestStepRun/AFailedProgramsNote_QuotesNoneOfItsOutput`: the note ended with the program's output.
- `TestWithFormatStep`: a Stuck row formatted, a repeated note was posted twice, and with posting removed nothing was posted.
- `TestImplementerEntry_AToldFormatStepRunsOnceTheRowIsDone` and
  `TestSamplerSessionEntry/AToldFormatStepRunsOnceTheRowIsDone`: the bare producer came back.

## Self-check

- fix-code-correctness, LOW, `putBack` after a commit that landed: fixed; files are put back only while HEAD's tree is unchanged.
- fix-code-consistency, MEDIUM, "where a row ends" claims wider than the code: fixed-differently.
  The docs now name the verify gates and the build row, and the change description says that
  the Parent-Align, PR-Review and Finalize rows do not run the step.
  No code was added for those rows: code their fixers change still lands unformatted unless a later verify gate runs.
- fix-code-consistency, LOW, `docs/languages.md` testdata sentence beside `fmt`: fixed.
- fix-code-consistency, LOW, `implementer-spec.md` omits the format commit: fixed.
- fix-proposal, MEDIUM, notes carry program output and parser text into parent mail: fixed; a note holds neither, and the log does.

## Disputed

## Deferred

## Rulings
