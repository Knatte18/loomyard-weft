# A --host farm call waits for a farm a fresh listener or start expects

A `--host farm` gate call could fall back to this machine with "no farm is connected to the farm listener",
and a `lym gate farm start` minutes later would report the farm as connected.

## Cause

When a replaced lym binary drains a hub's farm listener, the next gate call starts a new one.
The new listener writes a fresh state record: no farm held and no farm lost.
`listenerLeaser.Farm` expected a dial only from a farm the listener had lost less than `farmlisten.RedialGrace` ago,
so it read this record as no farm at all, and the tier ran here at once.
The farm then dialled seconds later: either the farm server that served the old listener redials the same address within its backoff,
or the SSH start the same call had just begun in the background connects.

The hub's own records show the gap.
On the loomyard hub the listener process started at 11:46:18Z, the call's SSH start stamp is 11:46:19Z, and the farm's held connection dates from 11:46:28Z.
On the lym-csharp hub the SSH start stamp of the 11:14Z call is 11:14:05Z, after which the farm connected.

## Change

- The listener records when it started (`State.Started`).
  `State.AwaitsFirstDial` reports a listener that has held no farm since it started less than `farmlisten.FirstDialGrace` ago.
  That grace is the farm server's longest wait between dials plus a margin for the handshake.
  That ceiling is now one constant, `farmwire.RedialBackoffCeiling`, which the farm server's default backoff also uses.
- A call that asks for the farm, by its `--host`, its `beam.gate_host` or its upkeep key, now treats two more cases as a dial to wait for:
  a listener awaiting its first dial, and a start of the farm's server over SSH that a gate call began less than a minute ago.
  It waits the same way it already waits for a lost farm's redial, printing one line and reading the farm once a second.
- The wait's bound is the longest of these spans, `farmExpectBound`; each case ends the wait sooner once its own span has passed.
- The error that marks a pending dial is renamed `errFarmExpected`, and the wait `awaitExpectedFarm`, since a redial is now one case among three.

## Design decisions

- Only a call that asks for the farm waits for a fresh listener or an SSH start.
  An `auto` call still runs here at once in those cases, so its local runs never pay up to a minute for a farm they did not ask for.
  The existing wait for a lost farm's redial still applies to every call.
- A fresh listener does not hold back the background SSH start.
  The start is cheap, a farm server already running takes the pairing again, and it covers a farm server that died with the old listener.
- A start that failed, such as one to a farm machine that is off, leaves a call asking for the farm waiting until the minute has passed.
  The call does not read the start's outcome.

## Tests

`TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` starts a real listener with no farm.
It checks that a call asking for the farm reads a fresh listener and a recent SSH start as a dial to wait for.
A call that does not ask for the farm reads no farm.
Once both spans have passed, the call reads no farm too.

## Merge danger

**Door:** two-way
**Blast radius:** farm
