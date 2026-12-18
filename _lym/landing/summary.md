# Run every dobby pass inside the dobby's process

The dobby started one `lym batten run <slug>` process per pass, each at about 300 MB resident.
With many runs in flight these processes, the dobby and its runs' children all counted against one memory scope,
and the kernel killed the dobby with them.
The dobby now runs each pass inside its own process, on a goroutine of its own, so its runs share one process's memory.
A pass's own children are unchanged: its step loop, its agent sessions and its gate calls are still processes.
`lym batten run <slug>` by hand still runs one pass in a process of its own.

## What changes

- `battencli.RunPassInProcess` runs one pass of the `run` verb on the caller's goroutine, as the verb runs in the prime's anchor.
  The dobby's `SpawnPass` and `ResumePass` call it (`internal/beamcli/dobbypass.go`) and read its exit code and error text as before.
- A pass's panic is recovered and logged with its stack; the pass returns exit code 2 with an error envelope,
  which the dobby counts as a failing pass of that run, as it counted a crashed pass process.
  `sheddriver.DriveVerb` now releases the driver lock when its run panics, so the run is not left locked inside a live process.
- `runproc` gains an in-process record (`InProcessRecord`, `Record.InProcess`).
  A pass in the dobby registers one as the run's batten, so every reader of a live batten sees it as before.
  No end signals such a record, its host or the host's other children, and `QuitRecord` leaves it alone:
  a cancel, teardown or reap of one run's processes never reaches the dobby.
  The pass removes its record when it returns.
- An in-process pass watches the run's cancel lock, from one second doubling to thirty, and ends its context once a cancel begins.
  A driver whose context ends while a step runs now returns without settling or handing back the stop,
  so the cancel finds the run's locks free instead of a hand-back notice.
- `shedverbs.LoopSpec.Dir` sets the working directory of a loop's keeper.
  Batten sets it to the prime's anchor, since the dobby runs in the hub root, which is no worktree.
- A replaced lym binary now holds every pass, a task's first pass and a parked run's resume included,
  and the dobby's re-exec waits until no pass is in flight, so a re-exec never cuts a pass short.
  A failed re-exec lifts the hold for the rest of that process's life.
- At the end of a pass in the dobby, the pass no longer checks whether the dobby is live, since the dobby is its caller.

The driver's network-wait code moves from `sheddriver/drive.go` to `drivewait.go`,
and the dobby's pass wiring from `dobbydeps.go` to `dobbypass.go`; the file-length ratchet entries that shrank are lowered.

## Figures

Before, read with `ps` on 2026-12-18 on the installed build: the loomyard prime's dobby at 361 MiB resident,
with four `lym batten run` children going (peer-service-pairing, peer-watch-relea-followup-e1f1b8, skills-only-load-sources,
pattern-md-at-headroom) at 283 to 313 MiB each: five processes, 1536 MiB in all.
For nine runs, derived from that per-pass figure rather than read: ten processes, about 2.7 GB for the passes plus the dobby.
The after figure needs this build deployed with nine live runs, so it is measured after landing and is not given here.

## Design decisions

- The pass runs through the real `batten` command tree, with the prime's anchor seeded as its working directory,
  so a pass in the dobby and a pass by hand share one body; only registration, the cancel watch and the end differ.
- A pass in the dobby no longer survives the dobby's exit. It did not before either for a stop,
  which ended the dobby's descendants; a re-exec is the case that changed, hence the hold above.

## Open risks

- A panic in a goroutine a pass starts on its own, or a data race between passes in shared code, still ends the whole dobby.
  The package-level state on the pass's path reads as read-only tables or synchronized values.
- A cancel that ends the step loop before the pass sees the cancel may leave the pass settling that stop for up to the cancel's lock wait;
  the cancel then reports the lock busy, and running it again finishes it.
- An in-process record outlives its pass only if the dobby re-execs with that pass in flight, which the hold rules out bar a failed re-exec.

## Check by hand

- After deploy, with nine runs driven: the dobby's resident memory and process count, against the figures above.
- `lym batten cancel <slug>` of a run whose pass the dobby is running: the dobby lives on and the cancel finishes.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
