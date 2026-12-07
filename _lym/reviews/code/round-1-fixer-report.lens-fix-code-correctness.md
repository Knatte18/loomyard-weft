```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix's changed code (fix-code-correctness).

1. **MEDIUM**: `internal/gatecli/redfirstcheckout.go`, `buildInWorktree`, `case timedOut:`. The reused `gateslot.BuildTimeoutLine` does not fit this path.
   - For a build that exceeds `timeout_min`, the refusal reads `gate red-first: lym gate test: build timeout: build exceeded timeout_min …; find the hang in this log; …; a session that is not the prime reports status: FAILED and the orch runs it; the build ran in the worktree, so the base's checkout has no … to link`.
   - "this log" does not exist: this build records no run and writes no log, and its output is on stderr.
   - The call is also labelled `lym gate test`, and the cause clause trails after the way forward.
   - Evidence: `internal/gateslot/runlog.go:36` (`buildTimeoutPrefix = "lym gate test: build timeout: "`) and `:390-392`.

2. **LOW**: same function, `case errors.Is(runErr, proc.ErrMemoryCap):`. A `gate red-first` call returns a refusal that opens `gate test: the build in &lt;dir&gt; did not start in a scope of its own`, and it drops the `noPackages` clause. Evidence: `internal/gaterun/stops.go:86-89`.

3. **LOW**: `holdBuildSlot`. `pool.KeepLimits(c.cfg.Limits())` does not cover the `pool.Limits()` call on the next line.
   - `KeepLimits` is a fallback only inside the pool's own `readLimits` (`internal/gateslot/pool.go:283-303`), while `Limits` is the raw loader (`internal/hubgeom/gateslots.go:31-41`).
   - If `gate.yaml` stops loading mid-call (the newer-build reconcile case `run.go:200-201` names), the build is refused with `read gate limits` even though `Acquire` would have proceeded on the kept limits.

Otherwise, the paths I traced hold:
- Exit 3, a passing build, an inherited slot, a shell that does not start and a failed acquire give the right result.
- The F5 switch gives the right wording for exit 0, zero test cases and unmatched test cases.
- `TiersValue` still returns `none` for an empty or `none` scoper with no tiers, and the existing `none` assertions in `loomcli` and `webstercli` use no `gate.yaml`.

No throwaway repositories created.

Further tool calls:
- grep of `ScopeStartRefusal`, the timeout-line constants, `TimedOut`, `GateSlots`, `originSlug` and `holdsParentLock`: their bodies were not in context.
- grep of `TiersValue` callers and their tests: the `loomcli` and `webstercli` tests were not in context.
- grep of the `loomcli` and `webstercli` `none` test rows: their fixtures were not in context.
