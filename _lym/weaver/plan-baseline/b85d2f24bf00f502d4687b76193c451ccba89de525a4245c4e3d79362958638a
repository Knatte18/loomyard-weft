# Card 10 — shedengine-rig

**Move:**
- `internal/shedengine#stuckProducer`
- `internal/shedengine#awaitingProducer`
- `internal/shedengine#noticeProducer`
- `internal/shedengine#outcomeSequence`
- `internal/shedengine#gatedOutcomeProducer`
- `internal/shedengine#scriptedRerouteProducer`
- `internal/shedengine#failingProducer`
- `internal/shedengine#callbackProducer`
- `internal/shedengine#recordingCommitStatus`
- `internal/shedengine#readRawStatus`
- `internal/shedengine#externalUpdate`
- `internal/shedengine#setPauseRequested`
- `internal/shedengine#seedWith`
- `internal/shedengine#pendingSeed`
- `internal/shedengine#enteredSeed`
- `internal/shedengine#statusJSON`
- `internal/shedengine#gotoShed`
- `internal/shedengine#tailShed`
- `internal/shedengine#haltOnBudget`
- `internal/shedengine#rerouteShed`
- `internal/shedengine#scriptedStuckShed`
- `internal/shedengine#validShed`
- `internal/shedengine#gotoTestProducers`
- `internal/shedengine#stuckHistory`
- `internal/shedengine#historyOf`
- `internal/shedengine#tailProducers`
- `internal/shedengine#blockShapedList`
- `internal/shedengine#exemptStuck`
- `internal/shedengine#cloneHistory`
- `internal/shedengine#intPtr`
- `internal/shedengine#mustStep`
- `internal/shedengine#driveWithStep`

**Intent:** Grow `internal/shedengine/testsupport_test.go` into the package's one rig (D3) for its internal tests.
Each listed producer fake, status seed or reader, shed builder, chain and history builder and step driver moves into it unchanged, with its doc comment.
A move within package `shedengine` changes no caller.
The file's header comment, which still speaks of batches 3 and 4, is rewritten to say it is the package's one rig for its `tier0` tests.

The `tier1` files are package `shedengine_test` and cannot reach this rig;
their rig is the helper set of `internal/shedengine/takeoverrun_integration_test.go`, which `internal/shedengine/replayfinalize_integration_test.go` already reuses, and the hub-flow card extends it.
Clones the move gathers side by side, such as the several status seeds, fold into one in the package's cut card.
