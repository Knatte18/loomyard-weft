# Run the dobby's batten passes in its own process

The dobby no longer starts one `lym batten run <slug>` process per pass.
It runs each pass on a goroutine of its own inside the dobby process, through the new `battencli.RunPassInProcess`.
Each such process held about 300 MB resident, so a dobby with many runs filled its memory scope and was killed with them.
A pass's own children are unchanged: its agent sessions, its network git and GitHub calls and its `lym shed step` loop stay processes.
`lym batten run <slug>` stays as the verb for a pass run by hand, in a process of its own.
After a hand pass it still makes sure the parent worktree's dobby is live; an in-process pass leaves the dobby alone.

## What changes

- `internal/beamcli/dobbypass.go` replaces the dobby's process spawn.
  `spawnPass` runs the pass on a goroutine and delivers its exit code and error text once, as the old spawn did.
  A test binary runs no pass and gets `dobbyengine.ErrSpawnUnderTest`.
- `RunPassInProcess` recovers a pass's panic, logs it with its stack, writes an error envelope and returns exit code 2.
  The dobby then counts a failing pass of that run, and the dobby and the other runs go on.
- An in-process pass registers `runproc.InProcessRecord` (new `InProcess` flag, no process group) in the run-process registry.
  No end of a run's processes signals that record's process, so an end never reaches the dobby.
  The host removes the record when the pass returns.
- A cancel of the run now reaches a pass that no signal can reach.
  The pass watches the run's cancel lock, from one second doubling to thirty seconds, and ends its own context when a cancel holds it.
  A failing step re-reads the lock once more, so a step the cancel ended settles nothing.
- The bootstrap child of a pass in process is started in its own group and registered under the new `runproc.RoleBootstrap`,
  so a cancel's end reaches it.
  No such child starts once a cancel has begun.
- `sheddriver.DriveVerb` releases the run's driver lock when the driver panics, and a context that ends mid-step stops the driver with no stop decided.
  `shedverbs.LoopSpec` gains a `Dir`, since the loop's keeper no longer inherits a worktree as its working directory.
- `fabriccli`'s pass-in-flight check also counts an in-process batten record whose pid is the dobby's, so a pass with no driver lock yet still reads as in flight.
- The dobby's binary check re-execs only when no pass is in flight.
  While the binary on disk differs from the running one (`Deps.BinaryReplaced`, read on two calls in a row), no pass or task start begins.
  A run's pass exit that called for its next pass is kept until the hold lifts.
  After a failed re-exec the hold is dropped, so the dobby keeps driving on the old binary.
- `docs/overview.md`, `pattern/PATTERN-child-processes.md`, `pattern/PATTERN-daemon-wakeups.md`, `pattern/PATTERN-dobby-runs.md` and the package docs describe the new shape.

No test is cut or replaced.
New tests cover a failing step's re-read of the cancel lock, the held binary check and the held pass exit.
The timed cancel watch and the panic recovery in `RunPassInProcess` have no test.

## Memory and process count with nine runs

Before: one `lym batten run` process per run, about 300 MB resident each.
Nine runs therefore hold nine such processes, about 2.7 GB, plus the dobby: ten processes in all.
Those figures are derived from the 20 processes and about 6 GB seen on 2026-12-18, not measured.
`ps` on the installed build, read once when this was written, showed no `lym batten run` process live.
It showed one dobby at about 310 MB resident and the dobbies of other hubs at 60 to 75 MB each, none with a run process below it.
After: the figure is not measured here.
Nine runs are expected to add no `lym batten run` process, with the dobby carrying their passes.
It is measured after landing and deploy, on a dobby that holds nine runs.

## To check by hand

- A pause does not hold a running in-process pass.
  `setGateSlug` leaves the process's network gate slug alone for such a pass, since the gate is the dobby's and every pass in it shares it.
  A pause still refuses a new pass, and the pass's children keep the network gate that waits under the pause entry.
  The pass's slug carried to the gate, with the dobby loop ungated, is left undone.
- A recovered pass panic can leave hub locks held until the dobby restarts, and a panicking run is retried each probe tick.
  Containment covers the pass's own goroutine, not goroutines the pass started.
- A replaced binary holds every new pass until the passes in flight end, which can be long, with no bound on the hold.
  A pass mostly hands its work to the child's own driver, so the hold is short in practice.
- `registerSeededRun` and the bootstrap child's `runproc` record in `internal/battencli/bootstrapchild.go` are new paths with thin coverage:
  check that a cancel during a bootstrap ends the child and leaves no record behind.
- Start a dobby with several runs, cancel one, and confirm the others go on and the dobby stays up.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

The run-process record gains an `in_process` field and the `bootstrap` role, and the dobby's own binary reads and writes them.
A binary from before this change reads an in-process batten record without the field, so its end of the run's processes would signal the dobby.
A revert of the landing commit does not undo records written meanwhile; end the dobby's runs before reverting.
