# Start no farm server on a machine that serves no peer's hub

`lym machine start` started the own-user farm server whenever the peer record held the own-user mode with serving on.
A machine that only uses another machine's farm still holds that peer in its record, approved with no accepted hub.
On such a machine the server had no work to take, yet its start ran the farm probes.
A failed swap probe then showed up as a `failed` farm server in the start's result, even though the machine keeps its swap on purpose.

Now the farm server starts only when, on top of the mode and the serving switch, some approved peer has a hub this machine accepts work for.
A machine whose peers all have no accepted hub reports no farm server outcome and runs none of its probes.
The verb's exit code is unchanged: a farm server that fails still fails nothing, as before.
The peer service start is unchanged, since a machine that only sends work still links with its peer.

## Design decisions

- A machine counts as serving a peer when any approved peer has a non-empty accepted-hub list.
  That is the record's own statement of the work this machine takes, and it is what the authorized-key lines grant port forwarding by.
- The check lives in `internal/machinecli` beside the start decision, not as a new `peerengine` method, since nothing else needs it.

## Tests

`TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser`, renamed from `TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn`, gains the row `APeerWithNoAcceptedHubStartsNone`.
That row approves one peer with no accepted hub and loads the farm server's unit, then expects no farm server outcome and no unit start.
The rows that do start the server now approve a peer with one accepted hub, through the test kit's record writer.

## Merge danger

**Door:** two-way
**Blast radius:** machinecli
