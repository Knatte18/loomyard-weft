# Contain a panic in a goroutine an in-process batten pass starts

The dobby runs each batten pass inside its own process, but recovered a panic only on the pass's own goroutine.
A panic in a goroutine the pass started ended the dobby and every run it drove.
A recovered panic left every file lock the pass held without a defer to the long-lived dobby,
and the run got another pass on each probe tick.

Now a panic in a goroutine that the pass's `battencli` or `shedverbs` code starts, or in a `fabricengine` origin probe,
ends that pass alone.
The dobby halts the run, sends a notice, and re-execs itself once nothing else is in flight, which frees the locks.

## Design decisions

- The new leaf package `internal/gopanic` starts goroutines whose panic goes to a catcher carried on their context.
  With no catcher on the context the goroutine panics again, so a pass started by hand crashes as before.
  `gopanic.Group` covers goroutines with no pass context: it raises their panic on the goroutine that waits for them.
  The origin probes of the pair add and the origin reconcile in `fabricengine` use it.
- Tests in `battencli` and `shedverbs` refuse a bare `go` statement in their production files.
  The `shedverbs` files that run only in the loop and keeper processes are exempt.
- A panicked in-process pass returns the new exit code `dobbyengine.PassExitPanicked` in place of 2.
  It does not wait for the pass's other goroutines, which may hold the locks only a re-exec frees.
- The halt is stored in the dobby's state record as `pass_panic`, and no trigger gives a halted run a pass,
  a parked run's resume included.
  It lifts once a later process image finds the run's detached shed loop ended
  and batten's status file is then written again, as by a hand `lym batten run <slug>`.
- A first pass that panics before it leaves a status file is handled as a refused start, not marked as halted.
  The dobby still re-execs.
- The re-exec uses the new `selfexec.Watcher.Reexec`, which execs the binary whether it changed or not.
  No pass starts while the re-exec is owed.
  A failed attempt lets passes run through the next probe tick and is retried, with one notice.
- A panic of a goroutine that comes after its pass returned is only logged: it halts nothing and owes no re-exec.

## Not covered

Goroutines started by other packages a pass calls, such as `proc`, `gitexec`, `fswatch` and the creel client,
are still unrecovered, so a panic in one still ends the dobby.
Whether a pass reaches the bare `go` statements in `internal/loomshed/samplersession.go`
and `internal/verifytree/verify.go` was not established.

## To check by hand

- Goroutine panic in an in-process pass, `internal/battencli/inprocess.go`:
  the tests drive `runPassInProcess` with an injected body.
  None drives `RunPassInProcess` with the real batten command,
  so check that its cancel watch starts under the catcher's context,
  and that a panicked pass's in-process record is still removed.
- `panicHalt` in `internal/dobbyengine/passpanic.go`:
  a shed loop keeper the panicked pass spawned, whose loop has not yet taken its lock, reads as no loop.
  A later image could then record the halt's baseline too early, and a write by that loop would lift the halt.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
