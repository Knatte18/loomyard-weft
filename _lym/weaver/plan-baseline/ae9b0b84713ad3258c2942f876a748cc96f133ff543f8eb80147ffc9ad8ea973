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
a waiter that spawns a loop and returns its stop;
a second waiter that adopts the live loop, where waits double while nothing changes (sleeps 1s, 2s, 4s);
a second waiter whose wait returns to the floor on a change (sleeps 1s, 2s, 1s);
and a dead loop that stops as loop-exited.
The two second-waiter rows are the subtest "a second waiter spawns nothing and prints the loop's envelope" of `TestUntilStop_SecondWaiterAdoptsTheLiveLoop`, moved here whole.
Each keeps its no-spawn check, its envelope and its assertion of one beat per sleep, over a set `LoopSpec.BeatPath` whose file is removed on each sleep.
They are also the driver-beat rows, which `dobby-pass-wave-followup-a0c69b` extends here.
`TestUntilStop_SecondWaiterAdoptsTheLiveLoop` keeps its other two subtests for the cut card to judge.

**ImpactSummary:** One loop flow test gains two rows and one subtest moves into a new waiter flow; no production code changes.
