```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes on a concrete case and found no defects.

**Per function and branch: the case I ran, correct or not**

- **`repairReportBeforeGate` (`internal/burlerengine/engine.go:111`)**
  - **Error path:** `told` returns `(GateResult{}, err)`, and the wrapper returns them unchanged. Correct.
  - **Passing result:** `{Passed: true}` comes back unchanged. Correct.
  - **Terminal result:** `{Passed: false, Terminal: true, Findings: "…\n\nFull log: /x.log"}` also comes back unchanged.
    - This matches the shuttleengine contract: a failure marked `Terminal` ends the run with no re-prompt (`internal/shuttleengine/gate.go:41-47`).
    - The producer still finds the log path. `terminalGateStop` reads the first paragraph and then looks for the `Full log:` line (`internal/shedadapters/burlerfix.go:595-603`). Before this change the rewrite instruction was appended as an extra paragraph after it, so dropping it removes no data. Correct.
  - **Plain failure:** `{Passed: false, Terminal: false}` still gets the rewrite instruction appended. Correct.
  - **Wiring:** every entry of the fix table goes through this wrapper (`internal/burlerengine/fix.go:105`). The loomshed verify gate marks a budget-only result `Terminal` (`internal/loomshed/verifygate.go:255`), so the new skip covers the budget-only case. Correct.
- **New test row (`internal/burlerengine/fix_test.go:195-199`)**
  - `stopped != terminalStop` compiles. `GateResult` is comparable: its fields are bool, string, a `*bool` and an interface, and `gate.go:55-56` says the interface was chosen so the struct stays comparable.
  - With the code before this change, the result would have had extra findings appended, so the test would fail. It checks the behaviour it names. Correct.
- **`Result.BudgetAdvice` (`internal/verifytree/verify.go:193`)**
  - It now calls `BudgetAdviceReturning("resume it")`. Joining the pieces gives `…--reason &lt;why&gt;\", then resume it; each package's…`, byte-for-byte the old literal.
  - Its callers in loomshed, websterengine, weaverengine, webstercli and the pr-review gate therefore produce the same text as before. Correct.
- **`Result.BudgetAdviceReturning` (`internal/verifytree/verify.go:199`)**
  - Run with the landing step, it gives `…, then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line…`. It reads as one sentence, with no repeated "resume" and no repeated "send the run back".
  - An empty `returnStep` would give `then ;`, but no caller passes an empty string. Correct.
- **`gotoResumeStep` (`internal/landingshed/verifygate.go:641`)**
  - With `row = "Finalize"` it gives `run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree`. Correct.
- **Budget-only branch of `verifyGate.verdict` (`internal/landingshed/verifygate.go:629-630`)**
  - Both production callers pass `finalizeName = "Finalize"`: `finalize_batch.go:677` passes it directly, and `checkResult` gets it from `finalize_batch.go:695`, `finalize_preverify.go:201` and `fixerrun.go:468`, whose fixer row is `finalizeName` (`finalize.go:1229`).
  - So `--to Finalize` names the row the run halted on. Correct.
  - The `halting` flag and `gateHaltKind` are unchanged, so the halt still uses the budget-only halt kind. Correct.
- **Test expectation (`internal/landingshed/verifygate_test.go:300-301`)**
  - The expected substring `"lym gate baseline raise &lt;package&gt; --reason &lt;why&gt;", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree` matches what the code builds for site `Finalize`. Correct.

**Findings**

None.

Tool calls:
1. A grep for callers of `repairReportBeforeGate` and a read of `terminalGateStop` in `internal/shedadapters/burlerfix.go`. My context had neither the wrapper's call site in `fix.go` nor how the producer parses a terminal stop's findings.

I created no throwaway repositories.
