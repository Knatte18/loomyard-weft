```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1–F3 code and test changes for correctness, as the fix-code-correctness lens.

no findings

- **F2, `strandNotLive` in `restart.go`:**
  - An input where `Exited` returns the persisted state (same strand) now logs the dropped-relaunch line and returns `false, nil`. The next tick reads the strand down and ends the watcher.
  - An input where `Exited` returns a new strand (`s2` against `s1` in the tests) logs the relaunch line as before.
  - An `Exited` failure returns before the comparison, so it is unchanged.
  - No signature changed, so every caller still holds.
  - No test covers the new log branch. That is not a finding under the rubric, since a wrong log line loses no data and corrupts no state.
- **F1, new row in `TestWatcher_ExitedSessionRelaunchesTheOrch`:**
  - `st` is read after the first `e.tick()`, so `st.Strand` is the launched strand. It is compared to `stops` before `st = e.state()` reassigns it.
  - The row's `wantCalls` is nil and `e.calls` is empty, so `slices.Equal` holds.
  - `OwnerWatch` is built without `End` or `UnderAdopt`. The tier0 gate passed all 428 tests with the row, so a nil `UnderAdopt` is handled.
  - The red-check you ran removed the `ownerTick` call and made this row fail with `Tick = false`, so the row fails with the defect in place.
- **F3, `prompt_test.go` rows:**
  - The beam row still fails when the slug is not filled; your red-check showed it failing.
  - The prime row's `nil` want list still runs the one-line check and the separate no-`lym beam stop` check.

Throwaway repositories created: none.

Further tool calls: none. My context already held every changed file, the gate results and the red-checks.
