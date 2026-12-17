```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fixer's change set.

**MEDIUM: a landing does not always end a stated rise or keep what was measured** (`gateslot.KeepMeasurement`, `gateslot.SettleMeasurement`, `gatecli` `keepMeasurements`)
- The new text says "That task's landing sets the packages' baselines again" (`gatecli/doc.go`, PATTERN-test-speed). The code does this only if the newest non-empty pending measurement holds the raised package.
- Case 1: a task raises package P, which only tier 2 runs. The finalize call passes tier 2, then tier 4 or a lint fails, so nothing is kept. The rerun carries tier 2 as green and measures only tier 4. The landing folds no P, `foldPackage` is never called for it, and the rise stays for 14 days. Meanwhile no other task's landing sets P, so P is unjudged.
- Case 2: a passing finalize call keeps tiers 2 and 4. A second passing call, after a partial carry or a narrowed scope, measures only a subset. `b.Pending[slug] = ...` replaces the whole entry, so the dropped tiers and packages are never folded, and a raised one is never ended.
- Related, in a batch: when the leader has no pending measurement, `SettleMeasurement` deletes the members' pending entries and returns at `!found`, so their rises never end either.

**LOW: a CPU rise is dropped when the re-run lands on another host** (`gatecli/ratchet.go` `confirmed`)
- `overruns(..., rerun.host, ...)` judges CPU only against the re-run host's baseline.
- A farm run can re-run on this machine through `rerunOnFarm`'s fallback. If that host has no CPU baseline for P, or a looser one, a CPU-only finding disappears. The line printed is "its re-run came in within it", although CPU was never compared.
- This contradicts the new `doc.go` sentence "a re-run that judged no cost leaves them all".

I found no other wrong result or broken caller.

Extra tool calls:
- One `sed` read of `internal/state/state.go:146-156`, to confirm that `ReadJSON` wraps `ErrDecode` for the F14 branch; my context cut off before that line.
