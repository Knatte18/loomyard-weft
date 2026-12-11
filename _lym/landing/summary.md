# Key a tented session's TMPDIR on its run; sweep it once the run is gone

A tented start used to take one session directory under lym's temp root as `TMPDIR`, keyed on the worktree root.
Every start from one worktree shared it: concurrent sessions, revivals and lym's own runs of the worktree's code.
No sweep ever removed it.
Each start now gets its own directory, which is removed once the run it belongs to is gone.

## What changes

`lymtemp.SessionDir(rootPath, owner)` now takes an owner path instead of an opaque key (`internal/lymtemp/session.go`).
The directory is still `s` plus the first four bytes of the SHA-256 of the path, so one owner gets one directory.
A file beside it, `<directory>.owner`, holds the owner path.
It is written once, under a temporary name renamed into place, so the session's own `TMPDIR` stays empty of it.
A relative owner is refused.

`Root.Sweep` now also removes a session directory, and its owner file, once the owner path no longer exists.
Every new run directory triggers this sweep, and so does `lym cleanup`'s temp segment.
A session directory with no owner file is kept, as one made before this change is.
Run directories are swept as before.

The owner each start passes, through `tenting.ForAgent` and `shuttleengine.AgentConfinement`:

| Start | Owner |
|---|---|
| Launch, relaunch, account relaunch, gate re-prompt in a fresh strand | the run's record directory: the run directory, or an opened session's directory |
| Revival of a strand (`RevivalWrap`) | the run directory whose record names the strand's GUID, else the opened session's directory that does |
| Revival of a strand shuttle neither ran nor opened, or whose lookup fails | the worktree root |
| Code lym runs in a worktree (`CodeRunConfinement`) | the starting process's own run directory under the temp root |
| The operator's `lym claude` session | the starting process's own run directory under the temp root |

A run directory goes when shuttle's orphan sweep removes it or when its worktree is torn down,
so the run's `TMPDIR` goes at the next temp-root sweep after that.
lym waits on code runs and on the operator's session,
and its process run directory is removed at exit or swept after a crash, which then frees the `TMPDIR` too.

## Design decisions

- The key is the run's record directory, not the strand GUID.
  Reed mints the GUID inside `AddStrand`, after the pane line that carries `TMPDIR` is already built.
  A revival finds the same record directory by the GUID it is handed, so a launch and its revivals share one directory.
- Cleanup is a sweep on the owner path's absence, not removal calls at each end path.
  A session ends through several paths: shuttle's orphan sweep, a pair teardown, `reed down`, or removing the worktree.
  One rule in the temp root covers all of them, and also a crash between them.
- The owner file sits beside the directory, in the temp root, not inside it.
  The policy's `lym_temp` grant lets a tented process write the root, so a session can still rewrite or delete the file.
  It can only free or leak its own directory, since the sweep removes nothing but the session directory the file sits beside.
- An opened session's directory under `.lym/shuttle-open/` is never removed today.
  An opened session's `TMPDIR` therefore lasts until its worktree is torn down, not until the session ends.
- A strand with no run record and no opened-session record keeps one directory per worktree, as before.
  That directory has the same name as the old per-worktree one, so the first such revival adopts the old directory by writing its owner file.
  An old per-worktree directory that nothing adopts keeps no owner file and stays, as before.
- Code runs take the starting process's run directory rather than the session's directory.
  lym waits on them, so the process's own lifetime bounds them, and a strand lookup is not needed.

## To check by hand

- A tented launch on Linux under the `lym-agent` policy: `TMPDIR` inside the session is an `s…` directory with an `s….owner` file beside it naming the run directory.
- After that run's strand is removed and shuttle's orphan sweep has taken its run directory, the next lym start removes the `s…` directory and its owner file.
- A `lym gate test` from inside a tented session creates its run directory and session directory under the temp root, which the policy's `lym_temp` grant must let it write.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
