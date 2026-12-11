```yaml
lens: existing-paths
outcome: reported
```

Paths traced, per decision:

- **D2 identity binding, reed `Resume`** (`lifecycle.go:768`, `launchRevivedLocked` over `st.Strands` from `reed.json`): **breaks**. Resume relaunches and rebinds each strand by the GUID read from the tent-writable `reed.json`. Nothing in D2 ties the record it rebinds to the worktree whose state named the GUID.
- **D2 binding, replay and relaunch** (`RelaunchStrand`, `hold.go:94`, which looks the GUID up in `reed.json`): **breaks** for the same reason as resume.
- **D2 binding clear, server rebirth** (`clearAllPaneBindings` at `lifecycle.go:682`, `lifecycle.go:790`, `generation.go:153`): **survives**. A stale binding is caught by D2's pid check even before a reed process loads the state.
- **D2 binding clear, conflict repair at state load** (`spawn.go:405`): **survives**. A tent can only clear its own strands' bindings this way, which denies service to itself and nothing more.
- **D2 binding clear, conflict repair on the server-wide copy** (`serverpanes.go:165-168`): **survives** if the identity write follows only persisted state. That copy is never saved, so the repair there must not clear identity records. D2 lists "the repair of a conflicting binding" without saying which one; the gap is minor.
- **D2 record removal, `dropStrands` at resume** (DoneWhen) **and strand removal**: **survives**, since the record is removed "with the strand".
- **D2 record removal, `pairteardown` and `Engine.Down`** (session or server ended by name, not per strand): **survives functionally**. Records with stale bindings are left behind, and the pid check stops a reused pane id from matching. Orphans pile up in the per-user directory, which is not BLOCKING.
- **D3 `end` through `EndStrandProcess`, then `reconcileApplyPersistLocked`**: **survives**. Reconcile's untracked-pane reap reads the target worktree's `reed.json`, but it acts only in that worktree's own session.
- **D3 `relaunch` through `RelaunchStrand`, which needs `reed.json`'s `Held` set**: **degrades**. A task that sets `Held` false or drops the entry blocks its orch's relaunch. That is a MEDIUM, and incremental rules allow new findings only at BLOCKING, so I raise nothing.
- **D3 `replay` through `RevivalWrap`**: **survives**. Its worktree root and pane directory come from reed's geometry, not from `reed.json` (`reedcli/cli.go:137`, `battencli/wire.go:1376`, `areacli/inside.go:273`).
- **D5 runner writes under the target's `.lym`** (`runDirRoot` under the anchor, and engine `Prepare` writing `prompt.md` from caller text): **breaks**. A host process writes caller-chosen content through a path the tent can link anywhere, and the record names this exposure with no bound.
- **D7 `guardedPaths`** (`tenter.go:279`): **survives**. The added directories join the existing list.

Findings:

1. **BLOCKING, design, `_lym/discussion/decision-record.md:63-65` (D2).**
   - Summary: Reed sets the identity binding at resume, replay and relaunch for the strand GUID it reads from the tent-writable `reed.json`. A task can rewrite a held or unbound strand's GUID in its own `reed.json` to its orch's strand GUID. The next host resume or replay then binds the task's new pane to the orch's identity record. That record then has the same socket, pane and pid as the task's pane, so the broker places the task as the orch and grants orch scope.
   - Evidence: `internal/reedengine/lifecycle.go` `Resume` (lines 818-839 in my read) relaunches `st.Strands[i]` by its `reed.json` GUID through `launchRevivedLocked`. `internal/reedengine/hold.go:103` looks the GUID up in `reed.json` state.
   - Fix: in D2, reed sets a binding only on a record whose worktree, and socket, equal the binding engine's own anchor and server, and otherwise leaves the record unbound and logs. Add a broker-table row or a tmux-tier step in which a task rewrites a strand GUID in `reed.json` to another worktree's strand and is not placed as that strand.

2. **BLOCKING, design, `_lym/discussion/decision-record.md:170-171` (D5 Bound).**
   - Summary: The host runner writes the run directory, `run.json` and `prompt.md` (caller-chosen text) under the target worktree's `.lym`, which the tent can replace with a link. The Bound names this exposure but bounds nothing. A tent can start runs at will, and each one makes an unconfined process create a directory holding caller-controlled files anywhere the user can write.
   - Evidence: `internal/shuttleengine/attach.go:109` `runDirRoot(r.cfg, r.anchorPath)`; `relaunch.go:62` (engine `Prepare` writes the run directory's `prompt.md`).
   - Fix: in D5, the runner resolves the run directory root without following a link the tent can place (a component that is a link, or that resolves outside the target worktree, refuses the start), or creates it under a directory no tent can write. State that bound and add a broker-table refusal row for a linked `.lym`.

Tool calls:
- `sed`/`grep` on `internal/reedengine/lifecycle.go` `Resume`, plus the callers of `clearAllPaneBindings` and `clearConflictingPaneBindings`: my context lacked how resume picks the strands it rebinds, and where the binding clears run.

I created no throwaway repositories.
