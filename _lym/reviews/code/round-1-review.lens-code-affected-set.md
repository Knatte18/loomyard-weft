```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced the callers, readers, tests, docs and rule documents of each changed behaviour outside the lines the diff touches.

**Per-change set**

- **`RunView.ChildDriving` now also reads the child's run lock.**
  - Readers: `planPass`, `drivePasses` (passes.go), `recordListing` (listing.go:47, which writes `RunView` to the listing record as is). Covered.
  - Docs: the `RunView` field doc, the `childDriving` and `dobbyRunViews` docs, and dobbyengine `doc.go`. All updated.
  - Test: the `stepping` row in `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn`. Covered.
  - Other readers of the same locks: `childDriverLockHeld` (dobbynotice.go:375) and `driverAtWork` (innerrun.go:646) already count the run lock, so they agree. `runningStep`'s reason text ("no driver holds the child") stays true. Covered.
- **New `RunView.ChildHaltQuiet`.**
  - Readers: `planPass` and the `drivePasses` busy case. Covered.
  - The listing record gains a key. `recordListing` writes through `state.WriteJSON`, and PATTERN-tolerant-records already obliges readers to accept unknown keys. Covered.
  - Docs: the field doc, the `drivePasses` doc and the dobbyengine `doc.go` bullet are updated. Partly covered: see finding 1.
  - Test: two new `TestPlanPass` rows. Covered.
- **New `battenshed.HaltQuiet`.**
  - Its one caller is `childHaltQuiet`. It follows the same scratchDir and `battenrecipe.NameRunShed` convention as the existing outside readers `RespawnCapReached` (dobbynotice.go:310) and `StopEpisode` (dobbyrunwatch.go:59).
  - battenshed `doc.go` names it. Covered.
- **The revived marker can now hold `none`.**
  - Readers: `reviveDeadDriver` and `reviveFailed` (notice.go), both moved to `readReviveResult`. Covered.
  - Removers: Call (innerrun.go:582) and `warnHaltEpisode` (innerrun.go:945) remove it regardless of content. Covered.
  - `awaitingStep` calls `reviveDeadDriver` too, so an awaiting child with no strand now also gets a `none` marker. `HaltQuiet` excludes awaiting, and a later halt with a new history length clears the marker. Covered.
  - The `revivedFileSuffix` doc is updated. The battenshed `doc.go` line "revived once per halt" (doc.go:85) stays true. Covered.
  - Tests: the `NoStrandHasNothingToReviveAndNamesStart` and `AStrandDeadAfterNoneIsStillRevived` rows. Covered.
  - Other `ChildDriverNone` tests (innerrun_test.go:650–652, innerrun_respawncap_test.go:39/205) never assert the marker's absence. Covered.
- **The memory record gains `restep.off`.**
  - Its only writer and reader is `saveMemory`/`applyMemory`, both updated. The key is additive, which PATTERN-tolerant-records allows. Covered.
  - `binaryRestep` doc is updated. Covered.
- **The `innerrun.go` ratchet goes from 1273 to 1271.**
  - The file is 1271 lines on HEAD, so the entry matches.
  - PATTERN-file-length says a ratchet "may only shrink", and this is a tightening, not a loosened check. Covered.
- **dobbyengine `doc.go` was reflowed to stay under the 1000-line cap.**
  - The file is exactly 1000 lines. Covered, except finding 1.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. No PATTERN change is declared and none is needed.

**Findings**

1. **LOW · consistency · `internal/dobbyengine/doc.go:552-564`.** The package doc drops the sentence "The run still keeps the loop waking at the probe interval."
   - The new quiet-halt bullet relies on that behaviour: "A probe tick once its re-step is due gives the pass." That only happens because a skipped run keeps `d.busy` set.
   - The package doc no longer says a skipped run (driving or quiet) keeps the dobby waking at the probe interval. Only the `drivePasses` doc (passes.go:269) still says so.
   - Evidence: the dobbyengine `doc.go` diff hunk (removed line `//     The run still keeps the loop waking at the probe interval.`) and passes.go:269.

Tool calls:
1. Grepped for readers of `ChildDriving`/`ChildHaltQuiet`, the revived marker and re-step docs. The manifest did not list repository-wide readers or docs.
2. Read battenshed `doc.go` 60–110, searched dobbyengine `doc.go` for busy/idle text, and read `recordListing`. These were needed to check whether the doc sets and the listing record stay right.
3. Grepped dobbyengine `doc.go` for waking text, read `haltedWaitReason`, and checked pattern/doc mentions and `doc.go`'s length at base and HEAD. This confirmed the dropped sentence is not restated elsewhere and that the file is at the 1000-line cap.
4. Grepped docs/overview.md and the autonomy pattern, plus tests using `ChildDriverNone`. These were needed to check for docs or tests that assume no `none` marker.
5. Ran `wc -l` on the changed files, read the ratchet rule lines, and grepped the range's trailers. This verified the ratchet entry and the commit-message trailers.

No throwaway repositories were created.
