```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over db4600e17. I traced each changed function and branch by hand on concrete inputs.

**Per function or branch: the case run, and whether it is correct**

1. **`dobbyRunViews`, mtime read moved ahead of `listing.Read`.**
   - Case: the child goes awaiting→blocked between the mtime read (T0) and the derivation (T1). The listing carries Run=halted and the old mtime. The watch's `ReadChild` returns `Modified`≠listed, so it keeps the last child (running). `watchStop` sees halted with `ChildRead` and a running child, so no stop. On the next tick both reads agree and the stop is told once, one tick late. **Correct.**
   - Case: the child goes blocked→running (an orch or operator resume, no arbiter hold) between T0 and T1. Tick N-1 already told `halted; child blocked`. At tick N the listing carries Run=running and the old mtime. The watch rejects the newer child read and keeps last child=blocked, so the reading is {running, child blocked}. `watchStop` returns true through `childStopped`, and the dedup at `runwatch.go:200` fails because Run differs. A second line, `running; batten running at Run-Shed; child blocked at X`, is owed for a run that resumed. The tick after clears it. **Wrong:** see finding 1.
   - Same case with the arbiter holding the awaiting stop at Code-Bouncer: the held tick returns `unread`, so last child=running and nothing is told. **Correct.**
   - The re-judge after a code-tip settle (`dobbyreads.go:476-478`) still derives after the mtime read, so it behaves like the first two cases. **Correct.**
   - Error paths: `NamedWorktree` and `modTimeOf` now fail before `listing.Read`. A run whose records are unreadable used to `continue` (be skipped). If its child stat fails, it now aborts the whole listing. **Behaviour change:** see finding 4.
2. **`watchStop`, case `runfsm.Halted`.**
   - Halted with `ChildRead`=false (`childMissing`, or a nil `ReadChild`): stop. **Correct.**
   - Halted with the child read as blocked or awaiting: stop through `childStopped`. **Correct.**
   - Halted when neither status time moved: the child content equals the last read, so it agrees with the derivation. **Correct.**
   - Halted with a `ReadChild` error and last child=running: no stop. `ChildSeen` is not updated, so the next tick reads again. A persistent read error never tells the stop. **Wrong:** finding 2.
   - Halted derived from `childOnOrigin` (no local pair) with a stale `ChildRead`=true and running from an earlier reading: `ReadChild` returns found=false and `ChildRead` stays true. The stop is never told. **Wrong:** finding 3.
   - The rows level and `arbiterHoldsStop` are unaffected; the halted-over-running case no longer reaches the arbiter check. **Correct.**
3. **The `RunView.ChildStatusModified` doc and the `doc.go` paragraph.** The claim "the child read here is never older than the one it derived from" is false on the paths in findings 1–3.

**Findings**

1. **BLOCKING, design, `internal/dobbyengine/runwatch.go:244-247` (with `internal/battencli/dobbyreads.go:381-384`).**
   - The reorder opens a mirror race. A child that resumes between the mtime read and the derivation yields Run=running over the kept last child=blocked. The watch then tells a second stop line, for a run that resumed.
   - Evidence: `readWatchedRun` keeps the last child when `child.Modified` ≠ `run.ChildStatusModified` and `Last` is non-nil (`runwatch.go:244-247`). `watchStop` returns true on that stale child (`runwatch.go:324-325`). The dedup includes `Run` (`runwatch.go:200`).
   - The summary's design-decisions section covers only the block direction.
   - Fix: when the child read is newer than the listing, treat the tick as unread (owe nothing and keep the memory) instead of pairing the new Run with the old child.
2. **LOW, design, `internal/dobbyengine/runwatch.go:319-322`.**
   - While `ReadChild` keeps failing, a derived halted over a last-read running child is never told. Before this commit it was told on the derived state alone.
   - Evidence: the error branch at `runwatch.go:236-237` keeps the last child and leaves `ChildSeen` unset. The `watchStop` halted case needs `!ChildRead`.
3. **LOW, design, `internal/dobbyengine/runwatch.go:319-322`.**
   - When the pair is absent here, Run is derived from origin's child record (`pairteardown/runread.go:286`). `readNoticeChild` then returns not found (`dobbynotice.go:89-91`), and `readWatchedRun` leaves the remembered `ChildRead`/`ChildState` in place (`runwatch.go:250`). A halted run whose stale remembered child reads running is never told.
   - The new comment's claim that halted derives from "the child read here" does not hold for that source.
4. **LOW, design, `internal/battencli/dobbyreads.go:375-383`.**
   - A run whose records are unreadable, which used to be skipped with one Warn per episode, now aborts the whole listing tick if `NamedWorktree` or the child stat fails. That stat failure is non-ENOENT, so in practice EACCES or EIO.
   - Fix: move the two reads after the `listing.Read` error check, keeping only the `modTimeOf` ahead of `runfsm.Judge`, or skip the run the same way.

Tool calls: none. Throwaway repositories: none created.
