# Key a tented session's TMPDIR to its owner and sweep it

A tented start took its `TMPDIR` placeholder as a session directory keyed on the worktree root.
Every start from one worktree shared that directory, and nothing removed it.
Now each session directory is keyed on an owner path, and `Root.Sweep` removes it once that path is gone.

## What changes

- `lymtemp.SessionDir(rootPath, owner)` names the directory from the owner path's hash, not a free-form key.
  The owner must be an absolute path that exists; a relative or missing owner is refused, since the sweep would remove the directory at once.
- A file `<directory>.owner` beside the session directory records the owner path.
  It sits outside the directory, so the session's programs never see it.
  It is written under a temporary name and renamed into place, so a sweep never reads a partial one.
  Two owners whose paths hash to one name are refused, so no directory is shared.
- `Root.Sweep` now also removes:
  - a session directory, with its owner file, whose owner path no longer exists, or is a run directory the same sweep found dead;
  - an owner file whose session directory is gone, including a temporary one a crash left.
  A session directory with no owner file is kept.
  `lym cleanup` reaches this through its existing temp segment.
- The owner passed to `tenting.ForAgent` and `shuttleengine.AgentConfinement` is chosen per start:
  - a shuttle run's session: the run's record directory, so the temp directory goes with the run's record, for instance when its worktree is torn down;
  - an opened session (`Open`): its own session directory, which `Open` now creates before the tenter start so the owner exists;
  - an operator launch (`claudecli`) and code lym runs in a worktree (`CodeRunConfinement`): this process's own run directory from `lymtemp.Dir`;
  - a revival: the strand's run directory, else the directory of the session opened for the strand.
    A revival rebuilds its line from a stored line and knows no session, so it finds the strand through its run record.
    A strand shuttle neither ran nor opened, or whose record lookup fails (logged at Warn), keeps the previous behaviour:
    the worktree root owns the directory, so it lasts as long as the worktree.
- `docs/overview.md`, `pattern/PATTERN-lym-files.md` and the `lymtemp`, `cleanupcli` and `shuttleengine` package docs state the new lifetime.

## Design decisions

- The owner is a path, not a session id, so the sweep needs no registry and no live-process check: existence of the path is the signal.
- The owner file is separate from the directory so the session cannot read or alter its own ownership record.
- Sweep order is by entry name, so a dead run directory is judged before the session directories it owns, and both go in one sweep.
- The revival fallback to the worktree root keeps the earlier per-worktree sharing where no session key is reachable.

## To check by hand

- The operator launch and code-run owners are the starting process's run directory, which `lymtemp` removes when that process exits normally.
  The code in `claudecli` and `tenter.go` documents this lifetime; no test starts a real tenter session and confirms the directory outlives the confined program.
- `Sweep` now reads and removes more than run directories.
  Check that the lines on what it never touches, in `internal/lymtemp/doc.go` and `pattern/PATTERN-lym-files.md`,
  agree with the owner files it now removes.
- Confirm the merge danger below: the sweep deletes directories, which makes the door one-way.
  The blast radius reaches past `lymtemp` into the callers of `tenting.ForAgent` and `shuttleengine.AgentConfinement`
  (`claudecli`, `shuttleengine/tenter.go`, `shuttleengine/open.go`):
  a wrong owner passed there lets the sweep delete a live tented session's `TMPDIR`.
  `Open` also gains a `MkdirAll` of its session directory before the tenter start.

## Merge danger

**Door:** one-way
**Blast radius:** shuttleengine
