# Hold an in-process pass's board calls and records push under a pause

A pass the dobby runs on a goroutine of its own already carried its own network gate for its catch-up fetches, Bolt pull, owed pushes, hand-over and verdict fetches.
Its other network calls still went out under the process's installed gate, which the dobby never installs, so a pause neither held them nor marked them in flight.
They now go out under the pass's gate:

- the board pull and the prime claim of a start's owner check, and the owner pre-flight's pull, through the owner seams;
- the Worktree-Create board claim, through the same seams;
- the driver's board sync;
- the records push of a re-adopted pair's failed stop;
- the machine registration in the pass's catch-up.

A pause holds each under the run's slug and marks it in flight, and a cancel of the pass ends a wait there with the context's error.

## What changes

- `fabricengine`: `Bolt.PullThenCommitWritten` and `Bolt.Sync` take a context, and their pause admission waits at the gate it carries, else at the process's.
  `Bolt.PushRecorded` now takes an admission at its entry through the gate `SyncOptions.Context` carries, before any lock, as `Bolt.Pull` and `PushPairAnchored` already do.
  A push under the board sync's admission passes at once.
- `boardengine`: `PullBolt` and `Sync` take a context.
  `OwnerRequest.Context` and `Registration.Context` carry one into the owner write's and the registration's pull and pushes; nil carries none.
  Callers outside a pass pass `context.Background()`, which changes nothing for them.
- `battencli`: `armAt` sets the pass's gate before the start's owner check, in place of `wire`, so the board pull and owner claim of a start go out under it.
  `hubOwnerSeams` and `hubReadoptSeams` take the pass's network context function, and `battenCommitStatusDeps` the context its `Push` goes out under.
  `registerThisMachine` takes the catch-up's context.
- `docs/overview.md` names the calls the pass's gate holds.

## Design decisions

- The context is a parameter where a function had no options struct, and an options field where it had one, as the earlier gate change did.
  `boardengine` maps a nil options context to the background.
- A pass in a process of its own now moves the process's gate to its slug at the same earlier point, before the start's owner check.
  A pause of the run then holds that start's board pull and claim too, as it holds the rest of the pass.
- The status-commit seam never pushes, so its deps carry the background.
  The cancel verb runs in a process of its own and also passes the background.

## Not covered

A pause still neither holds nor marks the Land row's pull, a review's default-branch fetch, the bench pairs' archive pushes, the origin reconcile of a gone pair or of a resumed run, the pair-create row's read of a beam member's branch, or any GitHub call of a pass.

## To check by hand

- `TestPassNetworkGate` in `internal/battencli` gained rows for the start claim, the catch-up, the registration, the board sync and the records push; it was not run here.
  Its start-claim row drives `armAt` with a cancelled pass and relies on the start guard passing a slug with no board entry.
- `Bolt.PushRecorded`'s new entry admission also covers its other callers, the board squash and the hub-config heal among them.
  A process with an installed gate now waits at a pause before such a push rather than inside its push round.
- On a dobby with a run in flight, pause the run with `lym tender pause <slug>` while its pass starts or syncs the board.
  The pass's board pull should show a held line in the dobby's log and a waiting marker under the run's slug.

## Merge danger

**Door:** two-way
**Blast radius:** board
