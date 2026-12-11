# Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state

`strand-identity-tent-check` · Task · feature, reed, shuttle, cwd

Decision record: [Sketch](decision-strand-identity-tent-check.md)

Depends on: [`tent-account-dir`](design-tent-account-dir.md), [`tent-credentials-out`](design-tent-credentials-out.md), [`tent-creel-dobby`](design-tent-creel-dobby.md), [`reed-status-bar-two-rows`](design-reed-status-bar-two-rows.md), [`end-session-kills-shared-server`](design-end-session-kills-shared-server.md)

Filed from the Sketch `tmux-verbs-outside-tent`.

Takes: D7 whole; D2's record steps: reed writes the record at add (`addStrandLocked`, strand.go:383), creates none at resume, replay or relaunch, and removes it with the strand beside `removeLaunchScripts` (`removeStrandLocked`, strand.go:472-507, and the dead-name reclaim at strand.go:427), filed as `<socket key>/<guid>` under a new `internal/lymdirs` directory beside `ReedLaunchDirName` under `standalonestate.UserStateDir()`, written by atomic rename under `withOpLock` (lock.go:222); it sets the binding in `launchStrandLocked` (spawn.go:84-100), which every add, resume, replay and relaunch reaches, only on a record whose worktree is its engine's anchor and whose socket is its own server; it clears the binding where reconcile clears a gone pane (reconcile.go:274-280), in `killStrandPanes` (strand.go:811), at a hold (`EndStrandProcess`, hold.go:53) and at a server rebirth (`clearAllPaneBindings`, reconcile.go:161), and `clearConflictingPaneBindings` (reconcile.go:188) leaves the record as it is; `panebin_enforcement_test.go` names a new bind site if one is added. D5's one step here: the broker run directory, a new `internal/lymdirs` name under the per-user lym state directory. D8's step here: with `shuttle.tenting` off no D7 check runs. shuttleengine must not import hubgeom (hubgeom imports shuttleengine), so creel's hub socket directory is composed from `creelengine.SocketDirName` and `lymdirs.CreelSocketRootName`; the tmux socket directories come from exported helpers over `internal/reedengine/socketfile.go`; the connect and bind probe is a hidden `lym` verb in reedcli, run under the same confinement through tenting's check beside `probeScript`; `RevivalWrap`'s signature stays, so reedcli, battencli and areacli need no edit. `pattern-lym-files-confined-state` landed in 71a086ae8, so the record's constraint that the change carries a Pattern-Departure trailer no longer applies.
Delivers: a strand identity record per strand added from now on, with its pane binding kept by reed; the identity and broker run directories named in `internal/lymdirs` with its package doc naming both; `guardedPaths` holding both, the two tmux socket directories, reed's socket directory and creel's hub socket directory; the canary sockets, the socket listing and the hidden connect and bind probe at every launch, revival and code-run confinement resolved outside a tent, with revival and code-run checks passing the guarded paths they compute; the refusal naming the path or socket and the `_tenter/` grant to narrow; no canary for a confinement resolved inside a tent.
Exports: the identity record writer and binding setter, whose production callers are reedengine's add, launch, reconcile, hold and remove paths in this part; the identity and broker run directory names in `internal/lymdirs`, whose production caller is shuttleengine's `guardedPaths` in this part and reedengine's record writer for the first; exported tmux socket directory resolvers in reedengine, whose production caller is shuttleengine's check start in this part; the hidden probe verb, whose production caller is the check start through tenting in this part.

The part changes these packages:

- internal/reedengine (about 520 changed lines)
- internal/lymdirs (about 20 changed lines)
- internal/shuttleengine (about 230 changed lines)
- internal/tenting (about 140 changed lines)
- internal/reedcli (about 130 changed lines)
