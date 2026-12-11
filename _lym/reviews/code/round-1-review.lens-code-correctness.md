```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete case.

**Cases run**
- `updateState`, success with record found (`stop.go:36-52`): held waits fold into the read record, the change applies and the write lands. The handle then folds, clears `unrecordedUsageWaits` and takes the change. Correct.
- `updateState`, record absent: `rs = run.state` plus the change is written. `UpdateJSON` creates the parent directories, the same as the old `saveRunState`, so behaviour is unchanged. Correct.
- `updateState`, write or lock failure: an error comes back, the handle is unchanged and the held waits are kept. Correct.
- `updateState`, run.json present but undecodable: `UpdateJSON` stops before mutate (`state.go:166-169`). The old `saveRunState` overwrote the bad file from the handle; now every handle write fails on it. This is the same as `updateRelaunchRecord` already does, and run.json is written atomically. See finding 2.
- `updateState`, held ended wait already in the handle copy: `endOrAppendUsageLimitWait` at the same offset re-ends it with no duplicate. Correct.
- `updateState` over a record another process made terminal: the held waits are folded into the stopped record. Harmless; the record gains a true ended wait. Correct.
- `markStarted`, write fails: the handle still gets `Started=true` and the failure is logged. Correct.
- `finalize`, record stopped and interrupted by another process, outcome died: the record ends died with Interrupted and NoResume kept. A died record is resumable unless set aside, so the set-aside wins. On a failed write the handle's Outcome stays as it was. No production reader of the handle's `run.state.Outcome` follows `finalize` (only the attach scan's `c.state` reads Outcome). Correct.
- `relaunchForReprompt`, write fails: the new strand is removed and an error is returned. Correct.
- `relaunchForReprompt`, record stopped by another process before the write: the new strand's GUID and session are written into a record still reading `stopped`. The old strand is removed and `awaitStartup` runs. See finding 1.
- `relaunchForReprompt`, record absent: written from the handle plus the change. Correct.
- `loadSkillsThenPrompt`, write fails: `abandonStartup(died)` runs. The handle's PromptOffset stays as it was while `run.offset` is set; the later finalize writes only Outcome. Correct.
- `typePendingPrompt`, PromptOffset 0 in the record read outside the lock: the write sets PromptOffset alone; on failure an error is returned with the handle unchanged. The zero check is still made on that earlier read, but the value written is the events file's current size. Correct for the goal.
- `reconstruct`, record found: only PID changes. Record absent: the scanned state plus PID is written. Failure: logged. Correct for the record; the handle copy is still the scanned state, as at the base.
- `setOperatorHoldReminded`, `setAPIContinued`, `notifyHeld`, `persistDialogNotifiedOffset`, `persistEditLoopNotifiedOffset`, success and failure: each writes its own field and leaves the handle at its old value on failure. No other process writes these fields, so the handle-copy checks in front of them hold. Correct.

**Findings**

1. **MEDIUM, design.** `internal/shuttleengine/relaunch.go:78-97`. `relaunchForReprompt` writes the new strand into a record another process already made terminal. It still adds the strand, removes the old one and awaits startup, so a live strand runs under a `stopped` record. Attach and the running-record liveness readers then skip that strand, and the stop is ignored.
   - Evidence: `relaunch.go:79` calls `updateState`, which has no terminal check (`stop.go:36-44`). `updateRelaunchRecord` leaves a terminal record alone and reports `stopped` (`stop.go:110-113`), and its callers end the new launch through `endStoppedRelaunch` (`accountrelaunch.go:285-286`, `403-417`).
   - A stop by another process removes the old strand (`stop.go:215-219`). That gone strand is the same `ErrStrandGone` that sends Wait into `relaunchForReprompt` (`wait.go:659-661`), so this race follows directly from a stop.
   - At the base the whole-copy write turned the record back to running, which lost the stop in a different way. The fix makes the record keep the stop but leaves it naming a live strand that nothing removes.

2. **LOW, design.** `internal/shuttleengine/stop.go:36-46`. A run.json that is present but does not decode now makes every handle write fail permanently: `finalize`'s outcome, `markStarted` and the notice offsets. Before, the next whole save rewrote the file from the handle. There is no log naming the cause beyond each site's own Warn.
   - Evidence: `internal/state/state.go:166-169` returns before mutate runs on a decode failure.
   - The file is written atomically, so a partial write is unlikely; this is noted for completeness.

Tool calls:
- `sed -n 140,200p internal/state/state.go`: the `UpdateJSON` body, to see how it handles an absent directory and a decode failure. My context held only its signature line.

No throwaway repository created.
