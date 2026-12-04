```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points in the decision record.

**Decisions**, from the Goal only. The record has no `Added after Discussion` entries.
- **G1:** find why septim's farm is not connected when a call is made but is connected minutes later. The candidate causes are a reconnect gap after a listener restart, a production update, or an idle drop.
- **G2:** a `--host farm` call that finds no farm connected should wait a bounded time for one, or start it as `lym gate farm start` does, before it falls back.

**Per change**
- **C1:** the listener records when it started. This is `State.Started`, set at `internal/farmlisten/run.go:81`, with its doc lines in `doc.go`. It traces to G1, since the cause it records is the gap after a listener restart, and to G2.
- **C2:** `FirstDialGrace` and `State.AwaitsFirstDial` in `internal/farmlisten/state.go`. They trace to G2: they decide when a fresh listener is still expecting a dial.
- **C3:** `farmwire.RedialBackoffCeiling` in `heartbeat.go`, and `farmserve.DefaultBackoff` now uses it (`serve.go:115`). C2 forces this change: `FirstDialGrace` is derived from that ceiling, and PATTERN-code-conventions wants the value held as one named constant. The value stays 30s, so the farm server behaves the same.
- **C4:** `listenerLeaser` gains `asksForFarm`, plus `awaitedDial`, `errFarmExpected`, `awaitExpectedFarm` and `farmExpectBound` (in `farmroute.go` and `farmchoice.go`). This builds G2. It makes the bounded wait cover a fresh listener and a recent SSH start, the case where "start it as `lym gate farm start` does" applies.
- **C5:** the start stamp is read through `farmStartStamp` and `lastFarmStart` in `farmssh.go`. C4 forces this, because `awaitedDial` reads the stamp.
- **C6:** the doc comments in `farmdoc.go` and `farmchoice.go`. C2 and C4 force these, because the old text said only a lost farm's redial is awaited.
- **C7:** the tests. `TestAwaitExpectedFarm` is a rename forced by C4. The new `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` pins C4.
- **C8:** commit 82e58d445 rewraps a comment. C3 forces it.

**Per decision**
- **G1** is built by C1. The change description gives the listener-restart gap as the cause, with timestamps from the hubs' records. A production update or an idle drop shows up as a lost farm, which the existing redial wait already handles, so the diff leaves no part of G1 unaddressed.
- **G2** is built by C2, C4 and C5, with C3, C6 and C7 forced by them. The wait covers every call that asks for the farm: `--host farm`, a farm `beam.gate_host`, or the upkeep key. This uses the existing `asksForFarm` meaning of "the call expects the farm", so I read it as the Goal's `--host farm` call, not as extra scope.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both Goal points are built.

**Tool calls:** none. I made no throwaway repositories.
