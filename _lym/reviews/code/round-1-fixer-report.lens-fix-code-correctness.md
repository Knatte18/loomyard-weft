```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round's change set (ac3890678, daa73ac5a).

**LOW** — `internal/proc/memorycap_linux_test.go`, `TestRunScopedVia_TheScopeHoldsALowCPUWeightAndItsMemoryLimit`, the new `wantSwap` assertion in row `ACappedRunHoldsItsCap`: it fails on a host that does not account swap.
- The row's `wantSwap` is the literal `"0"`.
- On such a host the scope has no `memory.swap.max`, so the script's `cat ... || echo none` prints `none`, and `lines[2] != tt.wantSwap` reports an error.
- `internal/proc/processscope_linux_test.go:63` states that such hosts exist ("A host that does not account swap has no memory.swap.max to read") and tolerates the missing file.
- The uncapped row is unaffected, since `keptSwap` stays `none` there.

I traced these paths by reading and found no other fault:
- `runScopedPlatform`: a limit above 0; a limit of 0 with a carried cap; and a limit of 0 with no cap, where the scope check passes or fails.
- `ownMemoryLimits`: `memory.max` or `memory.swap.max` holding `max` or being unreadable.
- Both callers of `runTiedChild`.
- The carried-cap line on the tier and build routes.
- The new `inScope` tests, whose assertions would fail with the F2 or F4 defect in place.

Tool calls: none.
