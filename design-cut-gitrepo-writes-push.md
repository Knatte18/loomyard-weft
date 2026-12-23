# gitrepo: fold the local write, push, fetch and lock tests into their flows

`cut-gitrepo-writes-push` · Task · enhancement, git

Decision record: [Sketch](decision-cut-gitrepo-writes-push.md)

Depends on: [`cut-gitrepo-dead-push-reads`](design-cut-gitrepo-dead-push-reads.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part G3 of D11, over the helper file of cut-gitrepo-dead-push-reads. Of D8 it builds the Local writes, Push and fetch, and Remote-refs lock flows with their rows that must survive, the tier0 table of invalid arguments, and the rest of the Goes list. TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt keeps its name, since cmd/lym/testonlycode_linux_test.go rests on it.
Delivers: The six flows of the package stand, and every per-operation file D8 does not keep is gone.
Exports: No production symbol is added.

The part changes these packages:

- internal/gitrepo (about 500 changed lines)
