```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The only caller of `StarterWithArea` is `relay_test.go:1266`, and it passes the new `status` argument. `ensureThroughArea` is reached only through `ensure` (`start.go:231`). The `EnsureRelay` and `EnsureRelayWhileAway` entry points both set `startCreel` and share that path, so one change covers both.

I did not check whether any production code sets the `status` seam outside `productionStarter`. The grep shows nothing else assigning it, and the nil-status path behaves as before.

Throwaway repositories: none.

Tool calls:
1. `grep -rn "StarterWithArea|ensureThroughArea|startCreel"` over the Go files. My context held only the files the fixer read, not the repo-wide caller set.
