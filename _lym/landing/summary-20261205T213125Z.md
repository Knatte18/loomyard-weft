# Keep an orch role reread owed until the session reads it

A restart of the orch resumes its recorded session with a one-line restart pointer.
That pointer named the role file only while a role file was newer than `State.LaunchedAt`,
or while the recorded phase was `clearing`, `resuming` or `compacting`.
Every launch moves `State.LaunchedAt` to its own time.
So when a restart pointer that asked for a reread was lost before the session read it,
and another launch followed, the next pointer saw no newer role file and asked for nothing:
the role change was never reread.

## What changes

- `orchengine.State` gains `RoleRereadOwed` and `RoleRereadOnLaunch`, two optional JSON fields that an older state file decodes as false.
  `RoleRereadOwed` holds while the session may not hold the current role.
- `RenderRestartPromptFor` asks for a reread while `RoleRereadOwed` is set, beside the file-time and phase checks it already made.
  It now also returns whether the pointer asked, so the start can record it.
- A launch whose pointer names the role sets both fields: every fresh launch, and a resume whose restart pointer asks for the reread.
  The watcher clears them at the launched session's first idle turn end that falls after `LaunchedAt` and that no usage limit stopped.
  A turn end at or before `LaunchedAt` can be the launch's skill-load turn, which comes before the pointer, so it settles nothing.
- A typed `/clear`, an automatic compaction and a completed `/compact` set `RoleRereadOwed`.
  Only the reload pointer's turn end, or the session-start hook delivering that pointer, clears it.
- `ResetForFreshLaunch` keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`, so binding a strand the start did not launch keeps a reread owed and never lets that strand's turn ends settle it.

## The phase list

The phase list is right inside the clear cycle.
In `handoff-requested` the role is still in the context.
`clearing`, `resuming` and `compacting` are the phases in which the session may have lost it.
The gaps were at its edges, where the session returns to `idle` without having read a role pointer:
a reload whose pointer timed out, a reload step that was withdrawn, and a compaction whose role render failed.
The owed flag now covers each of them, since it is set when the role is dropped and cleared only when a pointer naming the role is read.
The phase list stays as a backstop for a restart that falls between typing `/clear` and saving the state that records it.

## Design decisions

- The flag is cleared only on evidence that the session read a role pointer, never when the pointer is typed.
  A spurious reread costs one file read; a missed one leaves the orch on an old role.
- A config change that alters the rendered role still reaches the session through the file times, since `RenderRoleFile` runs before every launch and rewrites a file only when its text changes.
- `soleOrchStrand` moves to `status.go` beside `trackedStrand`, and `storeReading` moves to `state.go`.
  This keeps `internal/orchcli/start.go` and `internal/orchengine/watcher.go` below their entries in the file-length list, which drop to the new counts.

## Tests

- `TestStart_ResumesTheRecordedSession` gains a row that seeds an owed reread with a current role file in the idle phase.
  The resume must name the role.
  Every row now also checks that the saved state records the reread as owed exactly when the launch's pointer named the role.
- `TestWatcher_LaunchRereadSettlesOnlyWhenTheLaunchedSessionAnswers` pins which idle turn end settles a launch's reread, as table rows.
- The clear-cycle, resume-timeout and compaction render-failure tests assert the flag at each step.

## Merge danger

**Door:** two-way
**Blast radius:** orch
