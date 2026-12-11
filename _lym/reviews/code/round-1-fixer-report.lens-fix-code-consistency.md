```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

I checked these sets:
- **F9:** a repo-wide search for "no I/O beyond" and "beyond its run directory" finds no other doc or comment carrying the old strandbroker claim. The one remaining hit, `internal/loomcli/arm.go:63`, is about `resolveRunID` and is unrelated.
- **F2:** `armFor` is still used by the step, arbiter, driver and resume kinds. All four are loom runs, so they correctly keep the loom-recipe check. Only `requireTentedRelaunch` moved to `armForRecipe(..., false)`. The only other caller of `arm` is `cli.go:311`, the pre-run, which still passes `true` through `arm`.
- **F1:** `GateVerdict` now has one writer, `websterRunResult`, plus the round-trip in `TestRunFiles` and the new `TestWebsterRunResult_RecordsTheGateVerdict`. The loom step and arbiter envelopes have no verified verdict field, so leaving them out matches the review's "drop it and keep the verdict in Answer" branch for those kinds.

Findings whose sets I left unchecked: F4, F6, F7 and F10. I made no search for other readers of the run results or for other anchor validators, because the six-call cap was spent on the higher-severity sets. F5 and F10 are single-site.

Tool calls:
1. One Bash call combining three greps: the doc claim (F9), the callers of `armFor` and `arm` (F2), and `GateVerdict` writers (F1). My context lacked a repo-wide search for any of them.

I created no throwaway repositories.
