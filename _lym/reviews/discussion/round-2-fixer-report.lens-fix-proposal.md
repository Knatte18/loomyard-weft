```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: challenging the review's proposals that the fixer carried out (R1, R2, R4, R5, R6, R7; R3 and R8 in the parts it followed).

1. **BLOCKING.** D3's new reconcile-spare sentence and Bound line "a cleared or rewritten `paneId` gets a pane no record binds reaped". The proposed spare rule leaves R2's premise reachable through resume, so a task can still get its run's loom driver pane killed.
   - Concrete case: the task clears or rewrites the driver strand's `paneId` in `reed.json`. The next host resume (reed start) reads liveness from `reed.json`'s bindings, so it relaunches the driver strand in a new pane. That relaunch overwrites the binding in the driver's record, which D2 allows because the record's worktree is the engine's own anchor. The old driver pane is now bound by no record and is reaped.
   - So the Bound's claim that only "a pane no record binds" is reached does not hold: a record-bound pane can be unbound first and then killed.
   - Evidence: `internal/reedengine/lifecycle.go:814-818` (Resume plans launches from `engineAliveIDSet(presentPanes(st.Strands, …))`, which are `reed.json` bindings) and `internal/reedengine/spawn.go:50-53,94-101` (launch overwrites `s.PaneID` and kills the replaced pane).
   - The proposal would need resume to also treat a strand as live while its record's binding names a live pane whose pid matches. Otherwise the Bound should name the relaunch-by-resume of a record-bound strand.

2. **MEDIUM.** D7's new revival clause: "passing the guarded paths a launch computes where it passes none today (`internal/shuttleengine/tenter.go:182`)". A revival has no launch to compute them from.
   - The engine-specific part, the provider account's files, comes only from `engine.Prepare` (`claudeengine.go:427`, `codexengine.go:339`).
   - Outside a launch, the only copy is the run record's `guardedPaths` (`rundir.go:171-173`; read back today at `tentingrestart.go:75,159`). That copy sits in the tent-writable run directory, so a tent could drop entries before a replay.
   - As written, the step is either undefined or rests on a tent-writable input. It needs to say which guarded paths a revival computes on its own (lym's install dir, Bolt config, gate prebuilt, git program paths and the new directories), and how the account files are resolved without the run record.

3. **LOW.** D2's lookup sentence: "a scan of the records under its server's socket key for the one whose binding names that pane id". This assumes one match.
   - A worktree whose engine ran no op since a server rebirth keeps a stale binding that can name a reused pane id. The scan can then find two records.
   - The following sentence refuses on a pid mismatch, so a stale record found first refuses a legitimate caller. The lookup should pick the record whose pane and pid both match.

No throwaway repositories created.

Tool calls:
- `lifecycle.go:768-800` and a grep for Resume's liveness source. My context lacked how Resume picks which strands to relaunch.
- A grep for `GuardedPaths` across `internal`. My context lacked where a launch's guarded paths come from and where they are stored.
