# Contain a panic in a goroutine a dobby's in-process pass starts

The dobby runs each batten pass inside its own process through `RunPassInProcess`, which recovered a panic only on the pass's own goroutine.
A panic in a goroutine the pass started, such as the cancel watch in `internal/battencli/inprocess.go`, ended the dobby and every run it drove.
A recovered panic was no better off: the file locks the pass held without a defer, such as the board write lock `fabricengine.Bolt.runPull` takes inside `runRule`, stayed held by the long-lived dobby, and each probe tick gave the run another pass.

What changes:

- New leaf package `internal/gopanic`, standard library only: `gopanic.Go(ctx, fn)` runs `fn` on a goroutine and hands a panic to the catcher `gopanic.WithCatcher` put on `ctx`.
  With no catcher on the context the goroutine panics again, so a pass run in a process of its own still crashes as before.
- `RunPassInProcess` puts a catcher on the pass's context and runs the pass itself through `gopanic.Go`.
  The goroutines the pass's batten and shed code starts in the dobby use it too: the cancel watch, and the shed loop waiter's keeper reaper and file-watch forwarder.
  On a panic the pass logs the stack, ends its context, writes an error envelope and returns the new `dobbyengine.PassExitPanicked` (84) at once.
  It waits for none of its other goroutines, since they may hold locks only the end of the process frees.
  The in-process run record is removed even when a goroutine of the pass registers it after the pass returned.
- The dobby reads `PassExitPanicked` as no failing pass.
  It marks the run halted in its state record (`RunState.PassPanic`), posts a notice with the way forward, and holds every pass, first passes and parked resumes included.
  Once no other pass is in flight it re-execs onto its binary through the new `Deps.Reexec` seam (`selfexec.Watcher.Reexec`, which execs whether or not the binary changed), so the end of the old process image frees the panicked pass's locks.
  On the prime the hibernate carrier holds this re-exec as it holds the binary check's.
- The halt holds against every trigger, probe ticks included.
  A status write while the panicked image still runs lifts nothing, since a goroutine of that pass may have made it.
  The first tick of the next image records the status file's modification time as a baseline, and a write past it lifts the halt.
  The way forward the notice names is to fix the cause, then run `lym batten run <slug>` by hand.

Design decisions:

- Only the goroutines the batten and shed code of the pass starts inside the dobby are wrapped.
  The shed loop, its keeper and its step children run in processes of their own, where a crash already frees every lock.
  Goroutines inside shared library packages (`proc`, `gitexec`, `fswatch`, `fabricengine`'s origin probes, the creel client) are left as they are: they take no context to carry a catcher, and a panic there still ends the dobby.
- A first pass that panics before its run has a status file has no run to halt.
  It owes the re-exec like any panicked pass, and its start is read as a refused start, which backs off.
- A re-exec that fails releases the hold on passes and posts a notice whose way forward is `lym beam stop`, then `lym beam start`.
  The halted run stays halted until a fresh start, since its pass's goroutines may still run.
- The in-process panic exit code moves from 2 to 84, beside the other pass exit codes the dobby reads by code.

To check by hand: no test drives a real panicking pass through a running dobby.
After deploying, a pass forced to panic in a goroutine should leave the dobby log with a `pass <slug> panicked` line and a `re-exec to free the locks of a panicked pass` line, and the run should get no pass until its status moves on.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
