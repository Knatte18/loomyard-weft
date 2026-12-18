```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through it.

**Per function or branch: the case run, and the verdict**
- `awaitChange` with `dir` existing and the file written later by `fsx.AtomicWriteBytes`. The rename into place arrives as a create event on the named entry, and `holds` is read again. Correct.
- `awaitChange` with the file already present before the watch starts. The watch is set up first and `holds()` is read after it, so no change is lost. Correct.
- `awaitChange` with `dir` missing. `watchNearest` watches the nearest ancestor. Each loop iteration re-watches while `watching != dir`, and each iteration blocks in `select`, so it does not spin. Correct.
- `awaitChange` when `Watch` fails for a reason other than absence (EACCES, inotify limit). `watchNearest` returns nil and "", `changes` stays a nil channel, and only the 1 s backstop wakes the wait. No spin, but the wake comes at 1 s instead of the old 10 ms, 20 ms or 250 ms poll. This is finding 1.
- `awaitChange` with `dir` removed while it is watched. The watch stays on the dead inode and `watching == dir`, so it never re-watches. A recreated directory is seen only on a backstop tick. Same degradation as the case above, folded into finding 1.
- `awaitChange` with a closed events channel. fsnotify closes `Events` only from `readEvents`' deferred close, which runs only on Close or `ErrClosed` (fsnotify `backend_inotify.go:345-365`). The only Close is `awaitChange`'s own, before it replaces the watcher, so a closed channel is never selected. Correct.
- `awaitChange` at the bound. `expired` fires in the `select` and the function returns false; each caller then fails the test with its message. Correct.
- `watchNearest` with the ancestor's entry already present after the watch starts. It closes that watcher and restarts at `dir`. Correct.
- `watchNearest` when a path component is a file. `Watch` fails with ENOTDIR, which is not `ErrNotExist`, so it returns nil and "". Correct.
- `watchNearest` when nothing exists up to the root. `parent == watched` returns nil and "". Correct.
- `eventuallyAt` wraps one file and fails with `what` at `eventualBound`. Correct.
- `awaitListenerState`:
  - A `ReadState` error calls `t.Fatal` inside `holds`, on the test goroutine. Correct.
  - On timeout it prints the last record read and `found`. Correct.
  - It returns a record for which `holds` was true. Correct.
- `awaitProvisioned`: the predicate guarantees `len(Farms) == 1` before `state.Farms[0]` is indexed, so the index cannot panic. A `Down` farm still fails at once, as before. Correct.
- `awaitState` delegates to `awaitListenerState` with `farmStatusBound`, which is the same 30 s as before. Correct.
- `waitFarmStatus` with the state record and the socket in one directory (`farmlisten.NewPaths`, `state.go:35-41`).
  - Holders and queue live in the state record, which `accept.go:238` rewrites, so their changes wake the wait.
  - A listener's lock is held before its state is written (`run.go:108-147`), so a change to `Live` from a start arrives with an event.
  - A killed listener whose socket stays on disk is caught by the backstop.
  - A predicate that is always true returns at once. Correct.
- `awaitFile` when the marker file is created empty and filled later. The write event re-reads it, `len &gt; 0` holds, and the data is returned. Correct.
- `farmmodules` `gate` helper: `rig.awaitIdleFarm` has the same predicate as the call it replaces. Correct.
- `helperLaunch` with mode `none` and `helperRoleEnded` removed. The remaining modes `error`, `late` and default are unchanged. Correct.
- The replaced callers (`waitPhaseOf`, `currentRunIn`, `runnerPIDOf`, `waitExitOf`, `readPIDFile`, the two line-file waits, the farmlink pid file) each watch the file their condition reads. Correct.

**Findings**

1. LOW, design, `internal/gatecli/test_integration_test.go`, `awaitChange` and `watchNearest` (diff lines 587-647). When fswatch cannot watch the directory, the wait falls back to the 1 s backstop with no log line. That happens on EACCES, an exhausted inotify limit, or a watched directory that is removed and recreated. A step that needs a wake within a few hundred milliseconds then fails. The clearest case is FrontLifeCycle's edited-plan step (`detachfront_integration_test.go:617-619`, `helperLateEnv=300ms`). Commit `5797d03` itself says a read one second late breaks that step. fswatch's own doc says the caller falls back to *its poll cadence*, which was 10 ms here before. Suggested fix: when `watcher` is nil, poll at the old fine cadence instead of the 1 s backstop, or at least log the watch failure.
   Evidence: `watchNearest` returns nil and "" at diff line 642-643; `awaitChange` passes a nil `changes` at lines 608-611; `fileWaitBackstop = time.Second` at line 557; `internal/fswatch/doc.go` holds the poll-cadence sentence.

No other finding: every other branch ran correctly.

Tool calls:
1. fsnotify `backend_inotify.go` (grep): whether fsnotify can close `Events` by itself. The manifest had only the fswatch wrapper.
2. fsnotify `readEvents` body and the location of `WriteJSON`: the exit conditions of the read loop.
3. `records.WriteJSON` and the `detachrun` phase write: whether the waited files are renamed into place. The manifest lacked the writers.
4. `WriteJSON` body, `phaseFile` and `readRunFile`: confirmed `fsx.AtomicWriteBytes` for the phase file. `readRunFile`'s read-side behaviour also showed.

No throwaway repository was created.
