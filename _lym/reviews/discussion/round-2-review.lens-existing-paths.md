```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the existing code paths that write or read what D2–D5 introduce or change. Four paths break.

**Paths traced, per decision:**
- D4, Webster end-gate whole rerun of a mixed result (`internal/websterengine/verifygate.go:588-604`). Breaks: the rerun's pass writes the tree's verified record, so a resume after the halt skips the gate (finding 2).
- D4, Weaver plan-level verify rerun of a mixed result (`internal/weaverengine/verify.go:160-175`). Breaks the same way as Webster (finding 2).
- D4, landing flaky rerun (`internal/landingshed/verifygate.go:386-417`). Breaks: it runs the failed tests alone and returns the second result, and no named field carries the first result's budget findings (finding 1).
- D4, landing `recordFailure` and `verdict` (`internal/landingshed/verifygate.go:87`, `:464`). Survives: both branch on `Unjudged()`, which D4's "branches on that flag the same way" covers.
- D4, Finalize halts on `check`'s `unjudged` bool (`internal/landingshed/finalize.go:1351-1356`). Survives under the same rule.
- D4, queue-batch chain gate and `bisectBatch` (`internal/landingshed/finalize_batch.go:158-166`, `:195`). Survives: `leadBatch` returning `(false, nil)` already means "land alone".
- D4, row verify `Terminal` and darn's failed-tests-alone arrival (`internal/loomshed/verifygate.go:170-203`, `:212-238`). Survives: the next arrival runs the full command, which measures afresh.
- D4, Weaver strand verify (`internal/weaverengine/strand.go:147`) and `lym webster verify` (`internal/webstercli/verify.go:90`). Survive: both branch on `Unjudged()`, covered by the class rule.
- D4, detach fixer's `endedUnjudged` (`internal/gatecli/detachfixer.go:122`, `:137-143`). Survives: D4 names the detach fixer, and it reads the gate's stderr lines the way the new budget line would be read.
- D4, the findings a fixer receives for a mixed result (`internal/loomshed/verifygate.go:291-316`, `internal/weaverengine/strand.go:176-188`). Breaks: every fixer gets the full log path, and sometimes the log tail (finding 4).
- D2 and D4, `lym gate red-first` tier runs (`internal/gatecli/redfirst.go:141-213`, `internal/loomshed/redfirstgate.go:215-264`). Breaks: the record is silent on them (finding 3).
- D3, re-run inside the farm attempt (`internal/gatecli/farmroute.go:112-149`). Survives: `report` runs while the deferred lease release still holds, so the lease can be kept through the re-run.
- D3, run-record `Launches` read by `lym gate report`. Survives: D3 keeps the re-run in a field of its own.
- D5, Finalize narrowing (`internal/landingshed/finalize.go:1340-1348`). Survives: an un-narrowed call is reachable when the merge-in brought nothing and no other call passed, or when there is no merge-in base.
- D5, a verified-tree skip of the `finalize` call (`internal/verifytree/verify.go:388`). Survives: D2's carried-run bound covers it.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:100-102`. The mixed-result rule says "its rerun's verdict keeps the first run's budget findings", but the only mechanism D4 names is a budget-only flag. That flag is false on a mixed first result. The existing landing flaky rerun returns `second`, a pass from `FailedTestsCall` that never ran the budget check, and Webster's and Weaver's whole reruns return the rerun's own result. None of them reads anything off the first result that carries its budget findings, so a flaky pass still drops them unless the record names a field such as "holds budget findings" that each caller carries across the rerun. Evidence: `internal/landingshed/verifygate.go:398-417`, `internal/websterengine/verifygate.go:588-604`, `internal/weaverengine/verify.go:169-175`.

2. MEDIUM, design, `_lym/discussion/decision-record.md:100-101`. When Webster's end gate or Weaver's plan-level verify reruns a mixed result whole and the rerun passes, `verifytree.Verify` writes the pass record for HEAD's tree and that command. D4 then halts on the carried budget finding, but the halt's resume, or any later call of the same command on that tree, returns `StatusSkipped`. So `lym loom resume` clears the budget halt without a cut. The record is silent on the verified record that the rerun's pass leaves behind. Evidence: `internal/verifytree/verify.go:388`, `:499`, `internal/websterengine/verifygate.go:594-604`.

3. MEDIUM, design, `_lym/discussion/decision-record.md:38-43` (D2's scope of checked calls). `lym gate red-first` runs its checks through the same tier runs (`runTiers: runTest`). D2 exempts `--copies` calls but not red-first calls, and D4's site classes omit the red-first gate. The red-first gate judges only by exit code: green, unjudged or no-test. A budget failure inside a red-first call would replace that exit code, and the gate would misread it as an ordinary failure, with no halt and no way forward. Evidence: `internal/gatecli/redfirst.go:141-213`, `internal/loomshed/redfirstgate.go:215-229`, `:252-264`.

4. LOW, design, `_lym/discussion/decision-record.md:102`. "A cold fixer handed it gets only the test failures" holds only for the parsed failures. Every fixer's findings also carry `Full log: &lt;path&gt;`, and the log tail when no failures section parses. The log holds the gate's budget line, so the fixer still sees the budget finding unless that line stays out of the log or out of the tail. Evidence: `internal/loomshed/verifygate.go:305-316`, `internal/weaverengine/strand.go:183-186`.

No throwaway repositories were created.

Tool calls:
1. Grepped the other `Unjudged()` sites (loomshed, red-first, Weaver strand, webstercli, detach fixer), because the manifest held only the four focus sites.
2. Read `internal/loomshed/verifygate.go:140-240`, the row verify's failed-tests-alone path, which the manifest lacked.
3. Read `verifyFailureFindings` and Weaver's `failureReport`, to see what a fixer receives; not in the manifest.
4. Grepped the red-first exit codes and `runRedFirst`, to find how red-first runs; not in the manifest.
5. Read `runRedFirst`'s tier-run wiring, to confirm it goes through tier runs.
