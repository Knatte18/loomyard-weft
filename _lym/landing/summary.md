# Hold an in-process pass's board syncs and pushes under its pause gate

An in-process pass carries its own network gate on its context, but some of its network git calls took no context.
The dobby installs no process-wide gate, so a pause neither held those calls nor marked them in flight.
They now go out under the pass's gate:

- the board pull and owner claim at the start, and the owner pre-flight's pull;
- the driver's board sync;
- the records push of a hand-back, and the push of a failed stop's commit at re-adoption;
- the machine registration in the catch-up.

The origin reconcile a pass runs still takes no context, so the pass's gate does not cover its `ls-remote` and fetch.

## Design notes

- `boardengine.PullBolt`, `boardengine.Sync`, `Bolt.Sync` and `Bolt.PullThenCommitWritten` now take a context.
  `OwnerRequest` and `Registration` gain a `Context` field.
  Callers that pass `context.Background()` or no context stay on the process's gate.
- `Bolt.PushRecorded` now passes the gate itself, the one `SyncOptions.Context` carries or else the process's.
- An in-process pass sets its gate in `armAt`, ahead of the start's board pull and owner claim.
  A pass run by hand in its own process still sets its gate in `wire`, once the start is past its refusals.
- When a cancelled or expired context stops the push of an owner write or of the machine registration,
  the board's background pusher is started to carry the commit.
  Each still returns the error.

## Merge danger

**Door:** two-way
**Blast radius:** board
