```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, file shape and behaviour the diff changes, I checked what calls, reads or asserts it.

**Per change: the set found, and whether the diff covers it**
- **`HaltQuiet` gains a `driverBeat` parameter.**
  - Production callers: `internal/battencli/dobbyreads.go:564` only. Covered.
  - Tests: `internal/battenshed/innerrun_halted_test.go:893`. Covered.
  - Docs: `internal/battenshed/doc.go:70-71` and the doc comment on `HaltQuiet`. Covered.
- **`childDriving` gains a `now` parameter and reads the beat.**
  - Callers: `dobbyreads.go:429`. Covered.
  - Docs: `internal/dobbyengine/passes.go` (`RunView.ChildDriving`) and `internal/dobbyengine/doc.go:93-94`. Both updated, so covered.
  - Integration test `internal/battencli/dobbyruns_integration_test.go:198-312`: its doc still reads correctly. It has no beat row; that is a coverage question for another lens.
- **`waitLoopEnvelope` gains a `beatFailures` parameter.** Its only caller is `loopwait.go:160`. Covered.
- **New field `LoopSpec.BeatPath`.**
  - Only `loomcli/looparm.go:51` sets it.
  - The batten Go driver (`internal/battencli/drive.go:244`) arms its own spec and writes no beat, which is intended.
  - The keeper and detached loop paths (`step.go:355-365`) arm the same spec but run `keepLoop` and `runLoop`, which write no beat. That is consistent with the doc.
  - Covered.
- **New file `driver.beat` under the steps dir.**
  - `.lym` placement: `pattern/PATTERN-lym-files.md` lists it as a cache. Covered.
  - The leaf name sits in `shedrun` beside other leaf names, and `.lym` itself is still named only via `lymdirs`. Covered.
  - Readers that list the steps dir (`shedverbs/steprecord.go:101` and `:146`) filter by the in-flight suffix, so they ignore it.
  - The waiter's directory watch (`loopwait.go:532` and `:543`) is filtered to the envelope and pid names, so the waiter's own beat writes do not wake it.
  - Covered.
- **`seam_enforcement_test.go` allowlist adds `shedverbs`.** `sheddriver`, already allowlisted, imports `shedverbs` and `shedrun`. So the direct import adds no new geometry dependency. Covered.
- **Path agreement.** The writer is `shedrun.DriverBeat(loc, runID)`, which goes through `runSegment` and `ResolveRunID`. The reader is `shedrun.DriverBeat(pair, SelfRunID)`, which resolves to `pair.WorktreeName` under the same anchor. They match when loom runs with the run id "self" or the worktree's name. Covered.
- **Declared PATTERN changes:** none are declared, so nothing to check.
- **Commit messages and departures:** no `Pattern-Departure:` trailers. The `Loosened-Check:` trailer falls under the loosened-checks rule, so I leave it to the handler.

**Findings**
1. LOW, consistency.
   - **Location:** `internal/shedverbs/doc.go:83`, `internal/shedrun/paths.go:657` and `internal/battenshed/innerrun_haltquiet.go:21-22`.
   - **Summary:** these docs claim the waiter always runs in the driver's own session, so a fresh beat shows that session alive. A tented driver's loom-step runs its waiter in the strand broker's process instead, so its beat vouches for the broker request, not the driver's session.
   - **Evidence:** `internal/loomcli/brokerrun.go:263-277`. `runBrokeredLoomStep` calls `c.driverStep`, which calls `shedverbs.RunUntilStop` (`internal/loomcli/drivewiring.go:420`) over the spec `loopSpecFor` armed with `BeatPath`.
   - **Fix:** state the claim as "the process running the waiter", or name the brokered case.

No throwaway repositories created.

Tool calls:
1. Grep for callers of the changed signatures and for stale wording. Needed to confirm there are no other callers or docs.
2. Grep of the integration test and battenshed for the driving wording. Needed to check the remaining matches from call 1.
3. `step.go:336-372` and the `PATTERN-lym-files` naming rule. Needed for the keeper and detached path, and for the `lymdirs` naming rule.
4. Grep for readers that list the steps dir. Needed to see whether anything parses the new file.
5. `steprecord.go:90-175`. Needed to confirm those readers filter by suffix.
6. `watchDirectory`'s name filter. Needed to confirm beat writes do not wake the waiter.
