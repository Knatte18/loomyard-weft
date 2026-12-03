# Fix gate test, report landed, drift judge guard and lost overrides

Four independent bug fixes.

Closes #379
Closes #380
Closes #382
Closes #378

## `lym gate test` runs in a plain git worktree (#379)

A git worktree made outside the hub, such as one a session creates for a subagent, holds no `gate.yaml`,
so `lym gate test` refused to run there.
When the repository's main worktree belongs to a hub, the call now takes that hub's gate config, slots and run records.
`lym gate report` run in the plain worktree reads the same records.

Such a call is narrower than one in a hub worktree:

- It takes explicit targets only; any other scope form is refused, naming explicit targets.
- It runs on this machine, never on the farm, since a farm run ships the tree of the hub's worktree.
- It neither reads nor writes the green record.
- Its detached runner registers with no pair, so no pair teardown ends it.

The config loading moves from `gatecli/run.go` to `gateload.go`, and the long-wait choice from `detachfront.go` to
`detachwait.go`.

## `lym report landed` blames no file (#380)

For runs with no index row, the listing computed the full report with no window,
which blamed every fix and unmapped landing in the parent branch's history to judge its freshness.
The listing reads only which commit landed each run, so it now leaves freshness unjudged.
It also lists each tag's kept records in one walk of the tag's tree.

The time per call was measured neither before nor after, and no profile shows that the blame was the main cost.

## The drift judge guard ignores the kept ask copies (#382)

The guard named `_lym/kept/asks/asks.json` and a report copy beside it as changes made by the judge session.
Lym's parent-review ask machinery writes that directory on every ask write, whichever session's ask it is,
but the guard exempted the copies only while every added or changed ask was the judge spawn's own.
It now exempts the whole directory, and the judge snapshot no longer copies the ask record.

The cost: an edit of those copies by any process goes unseen,
and the ask machinery rebuilds the live ask record and reports from them when the live record is missing.
The tests that expected such edits to be named are removed.

A resume whose guard check still names changes now ends the judge's window at that check,
when no judge chair is live and no end of the judge is recorded.
A file written later is then reported as another process's.
The window keeps its original start; a check that finds nothing starts a new window, as before.

## Local config overrides survive run start (#378)

Two paths removed or overwrote an override written with `lym config --layer local` while a task worktree was being set up.

**Hub reconcile.** A failed pair commit restored the whole config snapshot taken before the walk,
which removed every override file that was absent then.
A failure after the reconcile returns now restores only files the walk wrote,
and only while their bytes still equal what the walk left.
A failure inside the reconcile itself still restores the whole snapshot, since it names no file it wrote.

**Seed-Child.** It removed the local file of every module the run settings did not name,
and replaced the file of every module they did name.
It now removes only files it made itself.
In a file another writer made for a named module, that writer's keys win and the settings add only the missing ones;
an open map or whole entry the file holds stays whole.
The row records which files it made and which keys it added, so a later call can replace or drop its own.
If the combined file does not validate, the row stands Stuck.

This means a task's run settings no longer override a key someone else already set in the local file.
A key another writer later sets to exactly the value Seed-Child added is treated as Seed-Child's own.

## To check by hand

- **`lym report landed` timing** (`internal/reportengine/landed.go`, `ListLanded`): the speed-up is unmeasured.
  Time the verb on a hub with archive tags, with binaries built before and after this change.
- **Overrides of a named module** (`internal/battenshed/seamchild.go`, `writeRunSettings`):
  Seed-Child used to replace the whole local file of every module the run settings name,
  losing an override set while the run started.
  Check that the key-by-key laying described above covers it,
  for example with a `lym config loom --layer local` override set before Seed-Child runs.
- **Drift window on a re-step** (`internal/driftengine/verify.go`, `changedSince`, and `verifywindow.go`):
  a re-step over an open judge session used to date later changes as inside the first window.
  Check that ending the window at the guard check, while keeping its start, is enough for the halts #382 reports.

## Merge danger

**Door:** two-way
**Blast radius:** hub
