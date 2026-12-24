# Run the script of a released action in the prime

A released action now runs: the prime's dobby starts it once what it waits on is done,
a detached runner runs its `action.scripts` command in the prime, and the dobby settles the entry.
Until now a released action only waited, and everything that depended on it waited with it.

**Start.** The dobby gets an action step right before its start step.
It starts one action at a time, in release order, and an action takes no run place and no account.
A pause of the hub, an adopt hold, an owed catch-up, a replaced binary and an open front task of the prime each hold the start.
An action whose script the config no longer names fails at once.
One that needs the operator's release and lacks it for that script becomes a draft again.

**Run.** `internal/actionengine` holds the runner, and `internal/actioncli` its hub wiring and the hidden verb `lym action run`.
The runner takes the land lock and then the parent lock of the prime's branch, and holds both until its outcome is recorded.
In between it waits for a clean prime, pulls it, waits until origin holds its tip and runs the script tied to its own process.
The clean wait, the prime lock, the pull and the wait for origin each end after 10 minutes with a failure that names the step.
The run succeeds only when the script exits 0 and leaves HEAD where it was.

**Settling.** The runner writes only its own run record and logs, under `.lym/action/` in the Bolt checkout.
The dobby settles the entry from that record as `done`, with the commit, or as `failed`, with the reason.
A pause, an adopt hold or a front task that comes before the script starts leaves the action released.

Decisions a reviewer needs to know:

- Nothing runs a failed or unknown run again by itself, since a script may have changed something outside the hub before it failed.
- A recorded outcome wins over a dead runner, so the dobby reads whether the runner lives before it reads the outcome.
  What is left of a dead runner's script is ended before the action settles.
- A settling write applies only while the entry still names the judged run.
- A run started on another machine settles as failed, since its record is not on this one.
- An end of a subject's processes spares the runner, because a script cut off half-way leaves its work half done.
- The Land row's waits and effects on the prime moved behind `battenshed.PrimeWaits` and `internal/battencli/primeeffects.go`,
  and both Land and the runner use them.
- A done action stays on the board for 7 days before a prune takes it, and its row shows the commit, the time and any failure.
  `Board.Prune` takes the time for that and moved to a file of its own.
- `PATTERN-action-scripts` is new, and `PATTERN-dobby-runs` now covers actions.

New tests, each for an area no test covered:

- `TestActionFlow_OverOneHub` in `internal/actioncli` takes an action over a real hub from its release to `done`.
  It covers a landing that waits meanwhile, a pause and a front task during the lock wait, a script left by a dead runner,
  and a script that exits non-zero, runs past its timeout or commits.
- `TestSettleRunning_SettlesFromTheRunRecord` in `internal/actionengine` settles from each state of a run record.
- `TestActionStep_HoldsTheStartButSettles` in `internal/dobbyengine` covers what holds the dobby's step.

Not run:

- None of the tests above, nor the changed ones; the packages compile and vet clean.
- The detached start by a live dobby, with the runner's move into its own scope.
  To try it, release an action with a harmless script and read `runner.log` and `script.log` in its run directory.
- The Windows path, with its job object, which is only compiled.

## Merge danger

**Door:** one-way
**Blast radius:** board
