# orchengine: keep an orch role reread owed until a session read it

A reread of the orch role lived only in file times: `roleFilesChangedSince` compares a role file's time with `State.LaunchedAt`.
When a restart pointer naming the role was lost before the session read it, a later launch moved `LaunchedAt` past the change.
The next restart then rendered a pointer that asked for no reread, and the role change never reached the session.

## What changes

`State` gains two fields, `RoleRereadOwed` and `RoleRereadOnLaunch`, so the owed reread has a state of its own.

- `RenderRestartPromptFor` now returns whether its pointer asks for a reread, and asks for one while `RoleRereadOwed` is set, besides a changed role file or a phase inside a clear, resume or compaction cycle.
- A launch whose pointer names the role sets both fields: every fresh launch, and a resume whose pointer asks for the reread.
  `launchOrch` reports this to `relaunchStrand` as `namesRole`.
- An adopt sets `RoleRereadOwed` alone, since no pointer of that start is known to have reached the adopted session.
- A clear and a compaction set `RoleRereadOwed` through `oweRoleReread`, since both drop the role from the context.
- The reread is settled in two places.
  A turn end that closes the resuming phase, or the session-start hook delivering the pointer, clears it through `settleRoleReread`.
  For a launch, `settleLaunchReread` clears it on the first turn end after `LaunchedAt` that no usage limit stopped.
  A turn end at or before `LaunchedAt` may end the launch's skill-load turn, which precedes the pointer, so it settles nothing.
- A resume timeout leaves the reread owed, so the next restart names the role again.
- `ResetForFreshLaunch` keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`; a caller whose launch typed a pointer naming the role sets both.

The restart stencil's comment, the `orchengine` package doc and the `RenderRestartPrompt` doc name the owed reread as a further cause of the reread.
The package doc also now states the phase condition it already applied: the pointer names the role when the recorded phase lies inside a cycle.

The cycle phase list in `RenderRestartPromptFor` (`PhaseClearing`, `PhaseResuming`, `PhaseCompacting`) is unchanged.
The clear and the compaction now also set the owed state themselves, so a restart inside a cycle no longer depends on the list alone.

`soleOrchStrand` moves from `internal/orchcli/start.go` to `status.go`, and the file-length ratchet in `cmd/lym/filelength_test.go` drops for `start.go` and `watcher.go` to match.
`storeReading` moves from `watcher.go` to `state.go` beside the new helpers.

## Design decisions

- The owed state is two fields, not one.
  A reread a launch handed is settled by that launch's own first answering turn end.
  A reread a clear or compaction owes is settled only by the reload's pointer, so an ordinary idle turn end never clears it.
- A usage-limited turn end does not settle a launch's reread, since the session did not answer the pointer.
- The two fields are persisted in the orch state file as `role_reread_owed` and `role_reread_on_launch`.
  The change reaches `internal/orchengine` and the launch paths in `internal/orchcli`, so the blast radius is the orch as a whole.
- An older state file holds neither field, so both read as false and the first restart behaves as before.

## To check by hand

- `startAutoReload` calls `oweRoleReread` only after it holds the hold; the compaction found in `tick` also sets it, so a refused hold stays owed there.
  Check that an auto-compaction owes the reread on every path, not only after the hold is taken.
- `ResetForFreshLaunch` keeping `RoleRereadOwed` and clearing `RoleRereadOnLaunch` is pinned by `TestResetForFreshLaunch`.
  Check that every caller of `ResetForFreshLaunch` sets the two fields as its launch needs, since the reset itself only clears one of them.
- No end-to-end run with a real restart was done: a lost pointer followed by a second restart is covered by unit tests of the state transitions only.

## Merge danger

**Door:** two-way
**Blast radius:** orch
