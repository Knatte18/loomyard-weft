---
round: 2
focus:
  - "A batten pass now runs inside the dobby process (internal/battencli/inprocess.go, RunPassInProcess). Which process-wide state does a pass path write or read that was private to one pass before? Start at the pauserecord.SetGateSlug call in battenCLI.wire (internal/battencli/wire.go) and the single installed gate in internal/pauserecord/hold.go. With two passes of different slugs running at once, does each pass, and the dobby itself, wait under the right pause entry, and does the dobby have a gate installed at all?"
  - "Cancelling a run whose pass runs in the dobby: does the cancel reach every child the pass blocks on, including the bootstrap child started in internal/battencli/wire.go without a context, given that internal/runproc/end.go spares the host pid and what is below it? Does the driver in internal/sheddriver/drive.go avoid handing back a failure when the step loop fails before the cancel watch has ended the context?"
  - "Code that tells whether a pass is in flight or alive by its process: does it still hold for an in-process pass in every phase, including before it takes its driver lock (dobbyPassInFlight in internal/fabriccli/anchordeps.go)?"
  - "The hold on new passes once a replaced binary is seen (internal/dobbyengine/loop.go and passes.go): what happens to a run's owed pass while held, and after the hold lifts?"
  - "Do tests in the diff cover these paths so that a break would fail them: the driver lock released on a panic, a pass's panic turned into an exit code with its record removed, the replaced-binary hold, and the driver returning on an ended context?"
---

The entries follow the places where moving a pass into the dobby's process changes what a process boundary used to guarantee.
