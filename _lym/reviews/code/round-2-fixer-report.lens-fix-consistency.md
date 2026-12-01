```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I checked the changed text against these twins:
- **Doc and summary text:** the `doc.go` runner paragraph, the `RunInit` doc comment, the `summary.md` design-decision bullet and `sandbox_filter_linux.go:31`. All agree with the new `LimitCoreDumps(keepLowerHardLimit)`.
- **Callers:** `cmd/lymfarm/main.go:128` and `RunInit` are the only two, and both pass the non-root flag. The `!linux` stub got the matching signature.
- **Server call site:** it moved below the `testRoot` block, so `opts.NonRoot` is already set when it is read.

One leftover, not a finding. `summary.md:24` and `summary.md:56` still describe the core limit in general terms and don't contradict the change.

Tool calls: one grep for `hard limit|LimitCoreDumps|keeps 0|kept` across `cmd`, `internal`, `pattern`, `PATTERN.md` and `_lym/landing`, to find stale twins. My context didn't hold the other files in those directories.
