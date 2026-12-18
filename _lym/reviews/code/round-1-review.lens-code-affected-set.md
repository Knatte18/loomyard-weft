```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each changed output, signature and behaviour forces outside the lines the diff touches.

**What each change reaches, and whether the diff covers it**

1. **`repairReportBeforeGate` now returns a `Terminal` result as it is** (`internal/burlerengine/engine.go:111`)
   - Its only caller is `fix.go:105`, which wraps every fix-table entry. Covered.
   - Nothing reads the appended rewrite text. `fix.go:174` and `fix.go:280` branch on `result.Terminal`, and `shedadapters/burlerfix.go:594-599` (`terminalGateStop`) reads only the `Full log:` line. Unaffected.
   - Its doc comment (`engine.go:96-108`) is updated. Covered.
   - Tests: `fix_test.go:192-199` keeps the non-terminal case and adds the terminal one. `GateResult` stays comparable because `RepromptRecorder` is an interface (`shuttleengine/gate.go:55-56`). Covered.
   - Mentions in `docs/research/...calls.tsv` are measurement logs and need no change.
2. **New `verifytree.Result.BudgetAdviceReturning`, with `BudgetAdvice` delegating to it** (`internal/verifytree/verify.go:193-201`)
   - Callers of `BudgetAdvice` that keep the "resume it" text unchanged: `loomshed/verifygate.go:392`, `websterengine/verifygate.go:535`, `weaverengine/strand.go:214`, `webstercli/verify.go:106`, `landingshed/verifygate.go:560`. The output is byte-identical, so all are covered.
   - Wording assertions in other tests still match: `fixerrun_test.go:445` and `verifygate_test.go:300` look for "cut each named package's tests", which is still present. Covered.
3. **The landing budget-only `verdict` now closes with `gotoResumeStep(producer)`** (`internal/landingshed/verifygate.go:630, 640-643`)
   - Producers reaching it: `finalize_batch.go:677` and `:695`, `finalize_preverify.go:201`, and `fixerrun.go:468` through `s.run.row`. `fixerrun.go` is built only with `finalizeName` (`finalize.go:1229`). So every production path renders `--to Finalize`, which matches the row name the goal gives. Covered.
   - `verdict` doc comment (`verifygate.go:603-607`) and `doc.go:163` are updated. Covered.
   - The repository rule that `PATTERN-code-conventions` "Named constants" sets is not met; see the finding below.
4. **No PATTERN changes are declared in the directive**, so nothing had to land there. Every commit in the range carries a `Root-Cause:` trailer and none carries a `Pattern-Departure:` trailer. Covered.

**Findings**

- **BLOCKING, consistency.** `internal/landingshed/verifygate.go:640-643` (`gotoResumeStep`) repeats an existing literal.
  - The goto-and-resume way forward now exists twice as separate literals: `gotoResumeStep` builds `run "lym loom goto --to %s" and "lym loom resume" in the task worktree`, and `finalize_dirtyparent.go:20` already holds `gotoResumeWayForward = "lym loom goto --to Finalize" and "lym loom resume" in the task worktree`.
  - Both name the same verbs, so a rename of either verb goes stale in one place. `PATTERN-code-conventions` (pattern/PATTERN-code-conventions.md, "Named constants": "one named constant, declared once and referenced everywhere, never a repeated literal") forbids that.
  - Fix: derive one from the other, for example `gotoResumeWayForward` built from the same verb constant, or have the dirty-parent site call `gotoResumeStep(finalizeName)` with the leading "run " placed accordingly.
  - Evidence: `internal/landingshed/finalize_dirtyparent.go:19-20`, `internal/landingshed/verifygate.go:640-643`.

No other part of the affected set is left wrong.

**Tool calls**

1. Grepped `repairReportBeforeGate`, the rewrite-instruction text and "then resume it" across internal, contracts and docs, to find readers of the changed outputs that the manifest lacked.
2. Grepped the budget-advice wording in landingshed and verifytree tests, the stencils and `burlerengine/doc.go`, to find assertions on the changed text.
3. Grepped `shedadapters/burlerfix.go`, its test and `burlerengine/fix.go` for anything that depends on the appended rewrite text or the `Terminal` flag.

I created no throwaway repositories.
