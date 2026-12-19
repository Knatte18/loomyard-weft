# Card 17 — shedverbs-rig

**Move:**
- `internal/shedverbs#seedBlocked`
- `internal/shedverbs#seedRunning`
- `internal/shedverbs#gotoTexts`
- `internal/shedverbs#gotoSpec`
- `internal/shedverbs#sortedKeys`
- `internal/shedverbs#awaitingRow`
- `internal/shedverbs#afterStepReturning`
- `internal/shedverbs#readTrace`
- `internal/shedverbs#loopFixture`
- `internal/shedverbs#childScript`
- `internal/shedverbs#fakeChild`
- `internal/shedverbs#fakeChild.Wait`
- `internal/shedverbs#fakeChild.Quit`
- `internal/shedverbs#fakeChild.Kill`
- `internal/shedverbs#fakeChild.Record`
- `internal/shedverbs#newLoopFixture`
- `internal/shedverbs#loopFixture.run`
- `internal/shedverbs#traceIDOf`
- `internal/shedverbs#detachedLoopID`
- `internal/shedverbs#detachedArgs`
- `internal/shedverbs#loopFixture.execute`
- `internal/shedverbs#loopFixture.childIDs`
- `internal/shedverbs#historyOf`
- `internal/shedverbs#loopFixture.setStatus`
- `internal/shedverbs#loopFixture.readStatus`
- `internal/shedverbs#loopFixture.writeRecord`
- `internal/shedverbs#loopFixture.writeSuccess`
- `internal/shedverbs#loopFixture.writeError`
- `internal/shedverbs#continuing`
- `internal/shedverbs#halting`
- `internal/shedverbs#yielding`
- `internal/shedverbs#failing`
- `internal/shedverbs#childArgvs`
- `internal/shedverbs#fakeClock`
- `internal/shedverbs#newFakeClock`
- `internal/shedverbs#fakeClock.Now`
- `internal/shedverbs#fakeClock.Sleep`
- `internal/shedverbs#fakeClock.Awake`
- `internal/shedverbs#fakeClock.asleep`
- `internal/shedverbs#fakeClock.sleepCount`
- `internal/shedverbs#hangingChild`
- `internal/shedverbs#newHangingChild`
- `internal/shedverbs#hangingChild.release`
- `internal/shedverbs#hangingChild.record`
- `internal/shedverbs#hangingChild.Wait`
- `internal/shedverbs#hangingChild.Quit`
- `internal/shedverbs#hangingChild.Kill`
- `internal/shedverbs#hangingChild.Record`
- `internal/shedverbs#hangingChild.recorded`
- `internal/shedverbs#waitWorld`
- `internal/shedverbs#newWaitWorld`
- `internal/shedverbs#loopIDOf`
- `internal/shedverbs#waitWorld.spawnDetached`
- `internal/shedverbs#waitWorld.runDetached`
- `internal/shedverbs#waitWorld.sleep`
- `internal/shedverbs#waitWorld.recordedSleeps`
- `internal/shedverbs#waitWorld.spawnedIDs`
- `internal/shedverbs#waitFor`
- `internal/shedverbs#waitWorld.wait`
- `internal/shedverbs#envelopeAt`
- `internal/shedverbs#liveLoop`
- `internal/shedverbs#waitWorld.startLiveLoop`
- `internal/shedverbs#waitWorld.writePID`
- `internal/shedverbs#liveLoop.finish`
- `internal/shedverbs#liveLoop.die`
- `internal/shedverbs#fileExists`
- `internal/shedverbs#waitWorld.assertNotFailed`
- `internal/shedverbs#finishAt`
- `internal/shedverbs#runSecondWaiter`
- `internal/shedverbs#deadLoopWorld`
- `internal/shedverbs#assertLoopExited`
- `internal/shedverbs#assertLoopStop`

**Intent:** Grow `internal/shedverbs/testsupport_test.go` into the package's one rig (D3).
The goto status seeds and spec, the step-record and step-trace helpers, the loop fixture with its child script, fake child, fake clock and hanging child,
and the waiter's world with its live loop and assertions move into it unchanged, with their doc comments.
A move within package `shedverbs` changes no caller.
The file's header comment is rewritten: it says the file is the package's one rig for every tier's tests in package `shedverbs`,
and drops its claims that every fake is `tier1` and that no test builds a real hub, which the arming test now does.
The header comment of `internal/shedverbs/loopwait_test.go`, which names the fake runner of `loop_test.go`, names `testsupport_test.go` instead.
`internal/shedverbs/loop_helper_test.go` stays beside it as part of the rig file set, since `internal/shedverbs/export_integration_test.go` exports its helpers to the external test package.

The clones the move gathers side by side, such as the status seeds `seedStatus`, `seedBlocked`, `seedRunning` and `loopFixture.setStatus`, and the pollers `waitFor` and `waitUntil`,
fold into one each in the package's cut card.
