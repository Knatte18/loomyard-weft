# A --host farm call waits for a farm that is about to dial

A call that asks for the farm fell back to the local machine with "no farm is connected to the farm listener",
and `lym gate farm start` minutes later found the farm connected.
Two `--host farm` proof calls lost their run on the farm this way.
The likely cause is a gap before a farm dials a listener that is new to it; no record shows which gap either call fell in.
This change covers the two gaps below, and not an idle drop.
A replaced `lym` binary ends the listener, and the farm server dials the new one only within its longest wait between dials.
A start of the farm's server over SSH likewise dials only once its start probe passes.
A call that landed in either gap saw a listener with no farm and no lost-farm record, so it found no farm.

## What changes

- A call that asks for the farm, by its `--host`, its `beam.gate_host` or its upkeep key, now waits for a dial in two more cases, besides the redial of a farm lost less than `farmlisten.RedialGrace` ago:
  - the listener started less than `farmlisten.FirstDialGrace` ago and has held no farm since;
  - a gate call started the farm's server over SSH less than `farmStartRetry` ago and no farm has dialled since.
- A call that does not ask for the farm finds no farm in both cases, so its tier runs on this machine at once, as before.
- The wait reads the farm once a second, prints one line naming the reason, and ends when the farm is up or no dial is expected any more.
  It is bounded by `farmExpectBound`, the longest of the three spans, so a farm that never dials still ends in the local fallback.
- The listener's state record gains a `started` stamp, written when `farmlisten.Run` starts serving.
  A record without it, from a listener that predates this change, has no first-dial grace.

## Design decisions

- `FirstDialGrace` is `farmwire.RedialBackoffCeiling` plus 15s, one candidate's dial timeout.
  `farmserve.DefaultBackoff` now takes its maximum from the same constant, so the grace follows the backoff it is derived from.
  The value of the ceiling stays 30s.
- A farm server whose dial pass first waits out an unreachable candidate may dial after the grace.
  The grace does not cover that case; the call then runs here, as it did before.
- The "start over SSH" case reads the start stamp that `startFarmInBackground` already touches.
  `farmStartStamp` and `lastFarmStart` now hold that path and read, so the writer and the new reader share them.
  A start that failed leaves the wait to run out at `farmStartRetry`, when the next gate call may start the server again.
- `errFarmRedialing` is renamed `errFarmExpected`, and `farmAfterRedial` is renamed `awaitExpectedFarm`, since they now cover more than a redial.
  `placeTier` treats all three cases alike, including a farm request that fails while a dial is expected.
- `listenerLeaser` gains `asksForFarm` and a `now` clock, so a test can read a listener's record at a set time.
  Every construction of `listenerLeaser` outside `execution.leaser` must set `now`.

## Tests

`TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` covers a fresh listener, a call that does not ask for the farm, a recent start over SSH and a start older than `farmStartRetry`.
`TestAwaitExpectedFarm` and the lost-farm placement test follow the rename.

## To check by hand

Not run: a real replacement of the `lym` binary on a hub with a connected farm, to see the first `--host farm` call after it wait for the farm instead of falling back.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

The change also touches `farmlisten`, `farmwire` and `farmserve`.
The listener's state record gains a `started` field, which an older record lacks and reads as no first-dial grace.
`farmserve.DefaultBackoff` keeps its 30s maximum, now read from `farmwire.RedialBackoffCeiling`.
