```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

**LOW**: `internal/gatecli/detachspans.go`, doc comment of `recordCallWait`.
- **Claim:** "A record that cannot be written is logged and costs only the session's exclusion of that wait."
- **What the code does:** this holds only for the first write. If the first write succeeds and the end write in the returned function fails, the record keeps a zero `End`. `waitSpan` then counts the wait up to `min(to, Until)`, where `Until` is `f.deadline.Add(f.seams.grace)`. The session therefore has more time excluded than it waited, not less.

No other findings.

I checked these and they hold:
- **Call record:** the `defer` runs on the going, replay, signal and error returns.
- **`waitSpan`:** the stat skip and the clipping are sound.
- **`runWaited` and `WaitedWithin`:** they union both kinds of wait, and the new `TestAwait` row depends on that branch.
- **Added tests:** by the red run in context, each failed with its code broken.

Calls made:
1. `grep` of `internal/gatecli/detachfixer.go` and `awaitFixerStrand` in `internal/websterengine/verifyfixer.go`, to find any second fixer timeout that ignores gate waits. My context lacked both files, and I found no such timeout in the lines returned.
