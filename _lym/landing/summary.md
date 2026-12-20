# Run the dobby's pushers inside its own process

The dobby no longer starts a pusher process each time it starts a pusher.
Each pusher start the dobby makes, from its tick's pusher restart or from a batten pass it runs in process, now runs that target's pusher on a goroutine of the dobby.
The goroutine runs the same body the hidden pusher verb runs.
A start made by any other process, such as a shed step's commit or a resume, still starts the pusher verb as a detached process.

## Why

The study in `docs/research/dobby-pass-wave-followup-004f87.md` measured the prime dobby on `efe698cce`, driving 13 to 15 runs.
It started 269 direct children per hour, and 161 of those were pusher processes, one per round window per run.
With this change the dobby starts no pusher process at all, since every pusher start it makes runs on a goroutine.
That drop to zero follows from the code and was not measured.
The dobby's remaining direct child rate is to be measured after this change is deployed.
The dobby's own CPU is left as it is.

## What changes

- `runpusher.HostInProcess` makes a process the host of the pushers it starts.
  The starter's spawn then runs the pusher on a goroutine of the host and registers no process.
  A hosted pusher's panic is recovered and logged with its stack, and ends that pusher alone; the target's next start runs it again.
- A hosted pusher that holds its target's lock marks its holder record `in_process`.
  A takeover of a stalled holder never ends such a holder, because the pid the record names is the host's.
  A restart of the host frees the lock.
- `loomcli.HostPushersInProcess` sets the process's push round window and installs the host with the pusher body.
  `beamcli.runDobby` calls it, except in a test binary, which hosts no pushers in the same way that it runs no passes.
- A hosted pusher's records, landing and hand-over pushes carry their own pause gate on their context, so the dobby's own gate does not hold them.
  The board's pusher reads that gate's coverage of a hub pause before each attempt and stops while the hub is paused.
  Every other pusher's gate lets a pause pass, as the pusher process's exempt gate did.
  `pauserecord.GateCoveredContext` reads a carried gate's coverage.
  `fabricengine.PushPrimeCodeTip` now passes its pause admission through the gate its options' context carries.
- `pattern/PATTERN-pair-remote.md`, the package docs and `docs/overview.md` describe hosted pushers.
  The study's preamble and index entry record its pusher finding as acted on.

## Design decisions

- The push round window is process-wide, so once the dobby hosts its pushers, every push round the dobby opens waits it.
  That includes rounds a pass opens, such as a landing's push, which can now wait up to five seconds more for other pushes to join.
- Only the records, landing and hand-over pushes carry the pusher's own gate.
  The pre-push check, its rescue pushes and the parent step's fetches still go through the dobby's installed gate.
- When the dobby re-execs onto a new binary, a hosted push still in flight is cut off, just as an ended pusher process's push is.
  The new image's tick starts the pusher again.
  A hosted pusher also exits once it reads the binary as replaced, as a pusher process does.

## Tests

- `TestHostInProcess` in `internal/runpusher` is a new top-level test, since no test of that package covered a hosted start.
  It checks that a start runs on a goroutine, that a panic ends only that pusher, and that the hosted holder's record is marked in process.
- `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` gains a row checking that a takeover leaves a holder marked in process running and records the failed takeover.
- The `loomcli` tests pass a background context for the push calls.

## To check by hand

- After deploy, sample the prime dobby's direct children while it drives several runs, and confirm that no pusher process starts under it.
- While the hub is paused, confirm that a hosted board pusher leaves its push unpushed and that a pair's pusher still pushes.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
