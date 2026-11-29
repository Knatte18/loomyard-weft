```yaml
lens: fix-consistency
outcome: reported
```

**Task:** consistency check of the fix change set against its surroundings.

1. **LOW**: `internal/sheddriver/doc.go`, "Stops and halts" ("A stop handed over to a newer build takes the stale-build class"), and its twin in `_lym/landing/summary.md` ("A stop handed over to a newer build is `stale-build`").
   - This is not true for every hand-over. `classOf` tests `decision.Action == driveActionRestep, networkFailure(stop)` before the hand-over case, so a handed-over network-failure stop gets no class.
   - Such a stop can be handed over: `decideDrive` has the hand-over row above the network row, and `binaryEligible` admits any transient error.
2. **LOW**: `internal/sheddriver/doc.go`, "Stops and halts" ("at a halted run with no open stop at its key it opens a new one before its first step").
   - The F13 change added an exception for an unreadable record. `openFoundStop`'s comment and the landing summary state it, but the package doc does not.
   - The `Deps.StopRecord` field comment in `drive.go` names only the empty-`Path` case.
3. **LOW**: `CountAtRow`'s doc comment in `internal/sheddriver/stopcount.go` ("A pause, a verb's wait for the driver to park and a dead driver count nothing either").
   - The driver now produces `ClassStaleBuild`, and `countsAsHalt` excludes it.
   - The list of waits that count nothing omits the hand-over to a newer build.
4. **LOW**: the F15 halt-key format change reached `internal/shedengine/haltfacts_test.go`, but not its twin in `internal/shedengine/historyfold_test.go`. That file still builds `"Wait/1/blocked/" + e.At`, the old shape. The key is opaque, so no test result changes.
5. **LOW**: the `## Tests` section of `_lym/landing/summary.md` was not updated with the rest of that file. It names none of the new coverage:
   - the class table, the restart escalation, precondition halt and broken-store tests;
   - the wake row;
   - batten's stamped, halt-keyed notices;
   - the `opened`-record rows in the timing report.

Tool calls:
- One `grep` over the battenshed, battencli, shedrun, shedengine and reportengine docs and `loomcli/arm.go`, looking for twins about halt keys, hand-back markers and precondition halts. My context did not hold those files.
