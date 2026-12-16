```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **`RenderVerifyGateFindings` body split, same signature.** Covered.
   - Callers are `internal/weaverengine/verify.go:248`, `internal/weaverengine/strand.go:201` (batch gate) and `internal/websterengine/verifygatereport.go:36`.
   - The opening, the evaluation line and the failure text are concatenated in the same order with the same newlines, so the output is unchanged.
   - Its readers and tests still hold: `TestRenderVerifyGateFindings` (every failure shape), `internal/websterengine/verifygate_test.go:528`, `FixerState.Findings`, the fixer prompt, `summary.md` and the `weaver-body-verify-fix.md` stencil.
2. **New exported `runplan.RenderVerifyGateFailure`.** One defect in its comment (F1).
   - Callers are `RenderVerifyGateFindings` and `spentFixersCause`, both in production code.
   - The existing webster test reaches every branch through the wrapper.
3. **New `verifyOutcome.Report` field.** Covered.
   - `runVerify` is its only writer and `finishRun` its only reader.
   - The passed and halted returns leave it zero, as its comment says, and neither reaches the read at `run.go:835`.
4. **Text of the spent-ladder stuck reason.** Covered.
   - It passes through `stopReason`, then `RunResult.StuckReason`, then `internal/shedadapters/weaver.go:91-92`, which carries it verbatim.
   - No Go code outside the two packages matches on the old wording.
   - No stencil, spec, pattern file or plugin text I searched quotes it.
   - Both tests that drive this stop, in `run_test.go` and `reentry_test.go`, are updated. The first stop inside `stopVerify` still matches "plan-level verify".
5. **Findings no longer used as the spent-ladder cause.** Covered. The remaining `out.Findings` uses are the halt stop (`run.go:828`) and the fixer record (`run.go:839`), and both are still correct.
6. **`verify-gate.yaml` shape and content.** Unchanged. `spentFixersCause` clears the tails on a copy, after the file is written.
7. **Package docs and rule documents.** Covered.
   - `internal/weaverengine/doc.go` gains the new sentence, and its re-entry paragraph still holds.
   - `pattern/PATTERN-gate-slot.md:119` and `pattern/PATTERN-test-speed.md:56` describe the verify site, not the reason, so they stay true.
   - No PATTERN change is declared, so none is missing.
8. **Commit message.** Covered. The `Root-Cause:` trailer names the defect the diff removes, and there are no departure or loosened-check trailers to judge. The old ladder test's assertions are tightened, not loosened.

**Findings**

- **F1. NIT, consistency, `internal/runplan/verifyreport.go:161`**
  - Summary: the new doc comment says the function returns what failed "with no word on who acts on it next", but its own last line and the code contradict that.
  - Evidence: line 170 says a watchdog quit names "the operator's way forward". Line 200 writes "needs the operator to …; that is not yours to do", and line 179 writes "Commit or remove these paths".
  - Reach: the watchdog text cannot appear in Weaver's stop today, because `failureReport` (`internal/weaverengine/strand.go:227-241`) never sets `Hang` or `WatchdogWindow`. Only the comment is wrong.
  - Fix: reword the opening to what the function leaves out, for example "RenderVerifyGateFailure returns what failed in r, without the evaluation number, the re-prompt limit or a fixer's way forward."

No other member of the set is left wrong.

**Tool calls**

1. Searched contracts, pattern, docs, plugins and Go string literals for the stop's and findings' wording. My context had only searched some of the phrases.
2. Searched for `.Findings` readers in `weaverengine`, and for `runplan` or `verifyreport` mentions in the PATTERN files and `internal/runplan/doc.go`. My context lacked the full reader list and any rule text on the file.

No throwaway repository was created.
