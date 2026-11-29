```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that fails if the behaviour breaks.

**Per behaviour, the test that pins it**

1. **The spawn carries a fork prior's stuck-digest renames as `EarlierRenames`** (`recordedRenames`, non-waiting digest branch).
   Pinned by `TestRecoverBatch_DigestKeepsEarlierAttemptsRenames`, step "stuck recovery", which wants `[forkRename, stuckRename]`.
2. **`EarlierRenames` accumulates across a recovery chain** (prior's `EarlierRenames` merged with prior's digest).
   Pinned by the same test, step "done recovery": its prior is the stuck recovery's record.
   The prior's digest already holds the merged list, so this row checks the deduplicated result, not the accumulation on its own.
3. **`mergeRenames` keeps one entry per old glyph, as the later attempt renamed it, oldest first.**
   Pinned by the same test, step "done recovery": `Parse` is renamed again, the row wants `[stuckRename, doneRename]`, and `slices.Equal` checks the order.
4. **`PersistRecoveryTerminal` lists the earlier renames on the terminal digest ahead of the recovery's own.**
   Pinned by both steps of the same test.
5. **A waiting prior digest's renames stay out of `EarlierRenames`** (`recordedRenames`, the `DigestStatusWaiting` branch).
   None.
6. **A nil-digest prior (`prior.Digest == nil`) and a failed prior (a failed digest has no renames) keep the prior's `EarlierRenames`.**
   The summary claims the record keeps `EarlierRenames` through a failure, so the next recovery still carries them.
   None.
7. **`EarlierRenames` round-trips through `state.json`** (the new `json:"earlierRenames,omitempty"` field).
   This persists across the unleased wait between spawn and terminal persistence.
   None.
8. **Earlier renames stay out of the post-batch pass's input.** The pass's input is unchanged, so this is no new behaviour and no finding.
9. **Master template wording** is a stencil's static prose, so it is exempt.

**Findings**

- **F1 — LOW, design.** Location: `internal/websterengine/recoverbatch.go:455` (`recordedRenames`).
  No test pins the exclusion of a waiting digest's renames.
  If the `DigestStatusWaiting` check were dropped, a resumed waiting recovery would carry renames no post-batch pass applied, and every test would still pass.
  Evidence: `recoverbatch.go:455-457`. No test file references `EarlierRenames` or seeds a waiting record with renames (grep over `internal/websterengine/*_test.go`).
  Fix: add a step to `TestRecoverBatch_DigestKeepsEarlierAttemptsRenames`, or a row in it: a recovery reporting `NEEDS_PARENT` with a rename, then a resumed recovery done with none, whose digest lacks the waiting rename.
- **F2 — LOW, design.** Location: `internal/websterengine/recoverbatch.go:451-459`, against the claim in `_lym/landing/summary.md:26`.
  No test drives a failure between two recoveries.
  The summary says `EarlierRenames` survives a failed digest so that the next recovery still carries it, but no row records a failed recovery and then checks the next recovery's digest.
  A regression that cleared `EarlierRenames` on failure, or dropped it for a failed or dead prior, would go unnoticed.
  Evidence: `batchfail.go:139-146` writes a failed digest with no `Renames`. The test's steps (`recoverbatch_test.go:110-128`) are stuck then done only.
  Fix: add a step to the same test in which a recovery fails, for example on an amended card or a suspect path, followed by a done recovery whose digest still lists the earlier renames.
- **F3 — LOW, design.** Location: `internal/runplan/state.go:172`, the new `EarlierRenames` field.
  No test checks that the field survives `SaveState`/`LoadState`.
  In production the caller saves state after the spawn and reloads it fresh under the lease before `PersistRecoveryTerminal`.
  The new test keeps `fx.Deps.State` in memory between the two phases.
  `TestState_RoundTrip` lists its fields one by one and omits `EarlierRenames`, so a `json:"-"` tag, or a state rewrite that drops the key, passes every test.
  Evidence: `internal/websterengine/state_test.go:73-86`, where the recovery record has no `EarlierRenames`, and `recoverbatch_test.go:102-145`.
  Fix: set `EarlierRenames` on batch 2's recovery record in `TestState_RoundTrip`.

**Tool calls**

1. Grepped the `websterengine` tests for `EarlierRenames` and `Renames:`, and read the fixture and `driveRecoverBatch`: the reading manifest had no test-side code beyond the diff.
2. Grepped for `SaveState`/`LoadState` in the recovery tests and for round-trip tests: needed to see whether persistence of the new field is pinned anywhere.
3. Read `state_test.go:41-100` (`TestState_RoundTrip`): needed to see whether that round trip covers `EarlierRenames`.
