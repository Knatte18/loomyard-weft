# Card 21 — shedverbs-loop-flows

**Create:**
- `plan:internal/shedverbs#TestWaiterFlow` -> `func TestWaiterFlow(t *testing.T)`

**Edit:**
- `internal/shedverbs#TestUntilStop_SecondWaiterAdoptsTheLiveLoop`
- `internal/shedverbs#TestLoop_RunsUntilStopAndPrintsOneEnvelope`

**Uses:**
- `internal/shedverbs#newLoopFixture`
- `internal/shedverbs#newWaitWorld`
- `internal/shedverbs#continuing`
- `internal/shedverbs#halting`
- `internal/shedverbs#failing`

**After:**
- `19-shedverbs-waiter-rules`

**Intent:** Make the loop flow and add the waiter flow (D4), both `tier0`, over the rig's loop fixture and waiter world.

The loop flow is `TestLoop_RunsUntilStopAndPrintsOneEnvelope`, which already runs the loop over scripted children and asserts the one envelope it prints, with rows for children continuing until one halts, the halting states, a stop condition and a busy child.
It gains two rows, about 0.5 seconds in one `tier0` run, each asserting the envelope, the stop, the step count and the pid record:
a transient failure re-stepped once and then stepped on, and a failure that stops the loop with the status left failed.
Its doc comment says it is the package's loop flow.

`TestWaiterFlow`, in `internal/shedverbs/loopwait_test.go`, about 1 second in one `tier0` run: rows run the waiter over the world and assert its envelope, its sleeps and the spawned loop ids:
a waiter that spawns a loop and returns its stop; a second waiter that adopts the live loop;
the driver-beat case, which sets `LoopSpec.BeatPath`, removes the beat file on each sleep and asserts one beat per sleep;
and a dead loop that stops as loop-exited.
The driver-beat case moves here out of `TestUntilStop_SecondWaiterAdoptsTheLiveLoop`, which loses that subtest and keeps its others for the cut card to judge;
`dobby-pass-wave-followup-a0c69b` extends it here.

**ImpactSummary:** One loop flow test gains two rows and one subtest moves into a new waiter flow; no production code changes.
