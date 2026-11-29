```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes with concrete inputs.

## List

- **Gated fragment step 1, a `tier0` reported test** (`lym gate test --tier 0 ./internal/x -- -run '^TestX$'`): the call is valid and runs in the foreground. A pass goes to Step 3 and a not-ran goes to diagnosis. Correct.
- **Step 1, a `tier2` reported test:** `internal/gatecli/run.go:444` refuses a run agent's `tier2` call only when it names no package. Step 1's call names `<its package>`, so it passes. Correct.
- **Step 1, a `tier3` reported test:** the hub's `tier3` is not `manual` (`_bolt/_lym/config/gate.yaml:34-41`). The only `BilledTier` refusal in gatecli is for `--copies` (`internal/gatecli/run.go:478`). So the writer starts a billed LLM run on its own call. Wrong: see F1.
- **Step 1, a test that runs and fails:** neither outcome sentence matches (lines 14-17), so the writer falls through to "Edit the repository". That is the intended path. Correct.
- **Step 1, a call the gate refuses** (a bad selector, a missing tier): the refusal names its own way forward, which the writer follows. Correct.
- **Step 3, "beyond step 1's run":** a writer whose task has no reported failure makes no step 1 run, and the rule reads correctly with only the two later exceptions. Correct.
- **`TestDarnSpec`, gated row:** `gatedReportedFailureRun` matches fragment line 10 ("run that test once on your base yourself,"). `gatedReportedFailureAsk` is absent from the new fragment and present at base. `gatedNoGateStep` matches line 24. Correct.
- **`TestDarnSpec`, ungated rows:** `gatedNoGateStep` is absent from the ungated fragment, whose item 3 reads "3. Test with…". Correct.
- **`TestWire_DarnRecipe`, gated and ungated cases:** `wantStep`/`absentStep` swap on `wantGated`. The gated list holds line 24 and not `ungatedTestStep`; the ungated list is the reverse. Correct.
- **The doc comments in `stencils.go` and `spec.go`:** no logic changed; nothing to run.

## Findings

- **F1. BLOCKING, design, `contracts/stencils/darn/darn-fragment-make-change-gated.md:10-13`.** Step 1 has the writer run the reported test through `--tier <its tier>` for every tier, `tier3` included. That starts a billed, nondeterministic LLM run with nobody approving it. `PATTERN-test-speed` ("No gate runs `tier3`… Running it is the operator's call") and `PATTERN-test-stand-ins` ("a run asks its parent for it") forbid that, and nothing in `lym gate test` refuses it.
  - Evidence: `pattern/PATTERN-test-speed.md:65-69`, `pattern/PATTERN-test-stand-ins.md:75`, `_bolt/_lym/config/gate.yaml:34-41` (`tier3` has no `manual`), `internal/gatecli/run.go:478`.
  - Fix: step 1 keeps the ask to the parent for a `tier3` test, or skips the run and diagnoses.
- **F2. LOW, design, `contracts/stencils/darn/darn-fragment-make-change-gated.md:14-17`.** Step 1 names the outcomes "ran and passed" and "did not run" but not "ran and failed". The writer reaches the right path only by falling through to the next sentence, so one explicit clause would help.
  - Evidence: the same lines.

I made no tool calls; the context I inherited held everything this lens needed.
