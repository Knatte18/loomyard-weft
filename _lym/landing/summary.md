# Cap runs in flight across the hub with beam.hub_max_runs

`beam.max_runs` is worktree-wide: each dobby counts only the runs it drives itself.
Three beams at 8 each can therefore drive 24 runs on one machine, while the gate slots are shared by the whole machine.
This change adds `beam.hub_max_runs`, which caps the runs the dobbies of the prime and every beam drive on one machine.
Every dobby checks it before a start, beside its own `beam.max_runs`.

**The default of `8` applies to every existing hub on upgrade**, with no config edit.

## What changes

- **The key.** `beam.yaml` gains `hub_max_runs`.
  A negative value is refused, and `0` starts nothing in any worktree except an open front task.
  It is a machine key: the machine override may set it, and the local layer refuses it.
- **The start step** (`internal/dobbyengine/starts.go`).
  A start is held while the other dobbies' runs plus this dobby's own runs in flight fill the cap.
  The new `Deps.HubSlots` seam supplies the cap and the other dobbies' runs,
  read at most once per tick and only when a start is due.
  The dobby log records when the cap starts holding and when starts resume.
  A failed read holds the tick's starts without failing the tick.
- **The count** (`battencli.HubSlots`).
  It counts the prime's batten runs whose parent is another worktree.
  A run takes no slot when its entry is done or gone, when it is a pawl run without its landing hold,
  or when another machine owns it.
  A done run counts only while its driver lock is held.
  A run that does not read is left out with a warning, but an invalid anchor marker fails the whole read.
- **Status.** The header of a live dobby in `lym beam status` and the beam window shows the hub cap beside `beam.max_runs`,
  and a task the cap holds says so.
  `dobbyengine.View` gains `hub_max_runs`, and a waiting task gains `at_hub_max_runs` or `hub_unread`.
  When the hub read fails, the view still renders: it omits the cap and shows each task awaiting a turn as held on it.
- **The board README.** The Settings table gains a `Hub max runs` column beside `Max runs`, the same value in every row.
  A write to the key re-renders the board files.

## Design decisions

- **Only the prime's config stack decides the cap** (hub, machine and prime layers).
  A per-worktree read would let two beams disagree about a limit they share,
  so a beam's own `hub_max_runs` is ignored.
- **Counted per machine**, like the gate slots: runs another machine owns are left out.
- **No lock across dobbies, so the cap can be overshot.**
  A dobby may start up to the slots its own read leaves free,
  and its first pass is invisible to the others until it leaves a status file.
  Dobbies that start before then can together pass the cap by up to the free slots each of them saw:
  two idle dobbies with both caps at 8 can start 16 runs.
  The package doc states this bound.

## To check

- **An open front task starts past `beam.hub_max_runs`**
  (`startReady` in `internal/dobbyengine/starts.go`, and `BuildView` in `internal/dobbyengine/view.go`).
  This extends the exemption it already has from `beam.max_runs`.
  Every other start is checked against the hub cap, so confirm that an open front task should be exempt.
  Removing the exemption means dropping the `!pastMaxRuns` condition on the hub check,
  and changing the `AnOpenFrontTaskStartsPastAFullHub` row of `TestStartReady_HubMaxRuns`.
  The view then has to show the front task as held by the hub cap alone:
  its `isFront` condition also exempts that task from `beam.max_runs`, which stays.

## Merge danger

**Door:** one-way
**Blast radius:** hub
