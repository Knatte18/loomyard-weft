```yaml
lens: code-correctness
outcome: reported
```

Scope: code-correctness lens. For each function and branch the diff adds or changes, I ran a concrete case through the code, including the failure of each call it makes.

**Per function and branch: the case run, and the result**

- `createCirclingDecision`, render fails: returns before any file is made. Correct, but the error lost its path wrapping (NIT below).
- `createCirclingDecision`, `CreateTemp` fails (directory missing, EACCES): returns a wrapped error and leaves no file. Correct.
- `createCirclingDecision`, write fails part-way (EFBIG): `errors.Join(writeErr, Close())` returns the error, and the deferred `os.Remove` deletes the temp file. No decision file is left. Correct.
- `createCirclingDecision`, `os.Link` onto a name already taken: EEXIST satisfies `errors.Is(fs.ErrExist)` and maps to `ErrCirclingDecided`. The temp file is removed. Correct.
- `createCirclingDecision`, two concurrent creates: each writes its own temp file and only one link wins. The other gets `ErrCirclingDecided`. Correct.
- `createCirclingDecision`, kill between `CreateTemp` and the defer: a dot-prefixed `.round-N-circling-decision.md.*.tmp` is left behind. `highestCompleteRound` (`ParseRoundReviewName`), `liveSettleRecord` (`parseRoundFileName`) and `SegmentRan` (a fixed stat list) do not match it. Correct.
- `createCirclingDecision`, success: the published file keeps the temp file's 0600 mode instead of 0644 (NIT below).
- `settleCirclingAccept`, write fails: `AtomicWriteBytes` fails before the rename, so the pending accept stays. Correct.
- `writeRecordJSON`, directory absent: `AtomicWriteBytes` creates it. Correct.
- `writeRecordJSON`, write fails: an empty attempt directory is left and the earlier file is untouched. Correct.
- `writeRecordJSON`, `recordStartedTackler` rewrite fails after the spawn: the earlier `attempt.json` stays whole, so the attempt still counts. Correct, and it is an improvement.
- `ListTacklerAttempts`, attempt directory with no `attempt.json`: skipped. `settleFresh` (`tackler.go:228-273`) writes `attempt.json` before `prompt.md` and before the spawn, so a skipped directory never spawned and the budget count `len(attempts)` stays right. The next number is the last listed `Number`+1, so a retry reuses the same empty directory. Correct.
- `ListTacklerAttempts`, `attempt.json` holding `{`: the read error is returned and names the directory. Correct.
- `ListTacklerAttempts`, a temp file in `tacklerDir`: skipped as not a directory. Correct.
- `ReadMergeRecord`: a decode failure wraps `ErrMergeRecordUndecodable` through `%w: %s: %w`, and `errors.Is` matches either chain. An EACCES or EIO error does not wrap it. An absent file returns found false with a nil error. Correct.
- The other `ReadMergeRecord` callers (`failurereport.go`, `subjects.go`, the landingshed sites) only test `err != nil`, so their behaviour is unchanged.
- `AlignTip`, EACCES: returns the error and writes nothing. Correct.
- `AlignTip`, undecodable record: replaced with a fresh one. Correct.
- `AlignTip`, absent record: written fresh. Correct.
- `AlignTip`, sound record: `SetAlignedTip`. Correct.
- The new shedrecipe test: with `MergedTip` set in the plan-ahead record before plan, `Call` skips the merge and reaches `AlignTip` (`dependencyawait.go:206`). Pre-fix, `WriteMergeRecord`'s rename would replace the mode-0 file, so the test fails on the old code. Correct.
- `stepRecorder.begin`: `writeFileAtomically` creates the directory, and a failure is logged. Correct.
- `stepRecorder.write`, failure: no envelope exists, so `RunningStepPID` still sees the step running, `lastStepOf` reports it unfinished, and `loopExitStop` (`loopwait.go:732`) writes the interrupted record. Correct.
- `stepRecorder`, leftover temp files `&lt;id&gt;.json.N.tmp` and `&lt;id&gt;.inflight.json.N.tmp`: neither ends in `.inflight.json` nor equals `&lt;id&gt;.json`. Correct.
- `ConsumeAttempt`, Admit refuses: `marked` is false and nothing is removed. Correct.
- `ConsumeAttempt`, `MarkArbiterApplied` fails: returns the error with `marked` false. Correct.
- `ConsumeAttempt`, move path, status write fails: `UpdateJSON` → `writeJSONUnlocked` → `AtomicWriteBytes` fails before or at the rename, so no status was written. `marked` is true and `moveWritten` false, so the mark is removed. Correct.
- `ConsumeAttempt`, in-effect path, unchanged status write fails: the mark is removed, which is correct since nothing landed.
- `ConsumeAttempt`, in-effect path, unchanged status write succeeds: `Admitted` is not called and the mark stays. Correct.
- `ConsumeAttempt`, move written, then `base.Admitted` fails: `moveWritten` is true and the mark stays. Correct.
- `ConsumeAttempt`, `base.Admitted` is nil: the wrapper returns nil. Correct.
- `ConsumeAttempt`, removal fails with something other than ErrNotExist: `errors.Join` keeps both errors. Correct.
- `ConsumeAttempt`, the mark is removed after `Relaunch` has released both locks: LOW below.
- shedengine docs, resume write: the condition `st.State != StateRunning || !started` (`run.go:322`) fires for any halt and for a run at its start.
- shedengine docs, yield (`run.go:503-506`): writes nothing, so the status stays `running`, and the run lock is released when `Run` returns.
- shedengine docs, cancelled: `StateCancelled` is written only outside shedengine (`shedrun/intents.go:60`). The doc text matches the code.
- `fsizekit.UnderLimit`: the restore is deferred, so it also runs when `fn` calls `Goexit`. The soft limit is set under the hard limit. A short write is followed by EFBIG. Correct.

**Findings**

1. LOW, design, `internal/shedarbiter/consume.go:222-227`: the applied mark is removed after `shedengine.Relaunch` has returned, and `Relaunch` has by then released both the run lock (`defer runLock.Release()`) and the status lock (`UpdateJSON`'s `defer l.Release()`). A second consume of the same attempt that lands in that window reads the stale mark at `consume.go:49-54` and refuses with "already applied". That wrong refusal is reported to the run's parent, although a third try would succeed. The removal should happen while the lock is still held, either inside the mutate path or under the run lock. Evidence: `internal/shedengine/goto.go` Relaunch (`defer runLock.Release()`, `state.UpdateJSON`) and `internal/state/state.go:157-180`.

2. NIT, design, `internal/shedadapters/circling.go:197-201`: when `renderCirclingDecision` fails, its error is returned bare. Before the diff it was wrapped as "shedadapters: write circling decision &lt;path&gt;: …", so the error no longer names the decision path. Evidence: the diff's `circling.go` hunk; the old code wrapped `err` after `f.Write`.

3. NIT, design: the circling decision file (`circling.go:203`, `CreateTemp` then `os.Link`), its settle, the tackler records (`fsx.AtomicWriteBytes`) and the step records (`writeFileAtomically`) are now created 0600 where they were 0644. `CreateTemp` makes 0600 files, and a hard link or rename keeps that mode. Readers running as the same user are unaffected; no other reader was found. Evidence: `internal/fsx/fsx.go:57` and `internal/shedverbs/looppid.go:106`.

No other function or branch I ran gave a wrong result, swallowed an error or left state inconsistent.

**Tool calls**

1. `state.writeJSONUnlocked`, `run.go` 230-290 and `AlignTip` 60-140: needed to see whether a status-write error can follow a committed rename, and to check the cancelled and halt path.
2. The `loomshed` `AlignTip` call sites and `dependencyAwaitTestEnv`: needed to confirm the new shedrecipe test reaches `AlignTip`.
3. A grep of `settleFresh`'s numbering: needed to see how a fresh attempt's number is chosen after a skipped directory.
4. `tackler.go` 226-300: needed for the order of the `attempt.json`, prompt and spawn writes.

I created no throwaway repositories.
