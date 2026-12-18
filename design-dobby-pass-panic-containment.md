# Contain a panic in a goroutine an in-process pass starts

`dobby-pass-panic-containment` · Task · bug, dobby, batten · draft

Depends on: [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md), [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md), [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md), [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md)

## Seen

`RunPassInProcess` recovers a panic only on the pass's own goroutine, so a panic in a goroutine the pass starts, such as `stopOnCancel`'s watcher in `internal/battencli/inprocess.go`, ends the dobby and every run it drives.
A recovered panic leaves every file lock the pass held without a defer, such as the board write lock `fabricengine.Bolt.runPull` takes inside `runRule`, held by the long-lived dobby; a process exit used to free it.
The dobby gives a panicking run another pass on each probe tick, so it is retried, not halted.

## Idea

Add a deferred recover to every goroutine the batten and shed pass path starts.
After a recovered pass panic, halt that run with a mark the probe tick does not re-pass, and re-exec the dobby once no other pass is in flight, so the panicked pass's locks are freed.
