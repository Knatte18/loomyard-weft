```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. I reran the searches for the findings whose premise is a set and checked that the fix reaches every member.

Findings left unchecked: F24, F26, F30 and F31. Their premises are single sites, not sets, so they have no set search to rerun.

**Checked and covered:**
- **F28, rows that assert real time:** in the changed plan, only card 7 lines 93–94 carried a "within the grace" bound, and both now use generous deadlines. Line 89 checks only the outcome, "ends after the timeout plus twice the grace", so it is not a real-time bound.
- **F29 ruling, memory fields:** I grepped for `memory-cap`, `memory cap`, `MemoryLimit`, `MemoryMB`, `session cap`, `ErrMemoryCap` and `memory_mb` across every card. No memory field or row is left in cards 1, 4, 6 or 11. Card 12 keeps the `memory_mb` row and gained the `--copies` row.
- **F27, uses of `Timing.After`:** only the drain loop changed. `TestSocket` keeps `DefaultTiming`, and no other card uses a fake `After` on a connection the listener holds.
- **F22, the runner's exit paths and the processes the kill must reach:** card 7 now kills on every exit, and card 6 puts `runEnvKey` in the prebuild's env.
- **F25, every farm tier1 row that needs a RAM root:** cards 5, 12 and 13 all start their farm through `StartFarm`, which card 5 now edits. Cards 6 and 7 drive the runner and the session directly under `t.TempDir()` and need no mount.

**Findings:**

1. **LOW — card 12 line 48:** "`runFarm` releases the farm lease on every `fallback`, the local reason included". The release depends on `farmRunRequest`'s local reason arriving as `fallback`, but card 11 never says that.
   - Evidence: card 11 line 46 gives `fallback` only for "A `Run` that returns an error before the run started, a failed tree send or a drain's refusal".
   - Card 11 line 35 says `farmRunRequest` returns a local reason, but no line of card 11 says that `runFarmAttempt` passes that reason on as `fallback`.
   - So the "local reason included" member of the release set has no path in card 11.

2. **LOW — card 5 line 55, left unchanged:** "the tier1 tests that start `lymfarm serve` unprivileged without `-test-root`, which fail the mount". `StartFarm` now gives `CAP_SYS_ADMIN` to every one of its callers, so those tests no longer fail on the mount itself.
   - Evidence: these existing callers start `serve` without `-test-root`:
     - `internal/gatecli/farm_integration_linux_test.go:246`
     - `internal/farmlisten/server_linux_test.go:57`
     - `internal/farmlisten/server_linux_test.go:66`
     - `internal/gatecli/pair_integration_linux_test.go:111` (through the start script)
   - With the capability, their start fails earlier, at creating `/srv/lf`, because the namespace maps no root uid that could write `/srv`. It no longer fails at the mount.
   - The outcome is the same, but the stated reason is now stale.

Tool calls:
- A grep over every card for the F28, F29, F23 and F27 sets. My context held only the files the fixer read, not a search over every card.
- A grep for `StartFarm` callers and RAM-root constants in the code. The callers of `StartFarm` are outside the plan files my context holds.
