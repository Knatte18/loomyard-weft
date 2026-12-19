# Card 18 — shedverbs-step-rules

**Create:**
- `internal/shedverbs/steprules.go`
- `plan:internal/shedverbs#stepRefusal` -> `func stepRefusal(err error, busyKind, busyMessage string) (kind, msg string)`
- `plan:internal/shedverbs#childFacts` -> `type childFacts struct`
- `plan:internal/shedverbs#childStop` -> `type childStop int`
- `plan:internal/shedverbs#decideChildStop` -> `func decideChildStop(facts childFacts) childStop`
- `plan:internal/shedverbs#TestStepRefusal` -> `func TestStepRefusal(t *testing.T)`
- `plan:internal/shedverbs#TestDecideChildStop` -> `func TestDecideChildStop(t *testing.T)`

**Edit:**
- `internal/shedverbs#stepCmd`
- `internal/shedverbs#stepUntilStop`
- `internal/shedverbs#isConditionReason`

**Uses:**
- `internal/shedverbs/doc.go`

**After:**
- `17-shedverbs-rig`

**Intent:** Move the step envelope's kind, busy and transient mapping into pure functions (D2).

`internal/shedverbs/steprules.go` (new) declares them; neither makes a gate, verify-tree, git or file call, and neither holds a duration literal or an `MS` or `Ms` constant.

`stepRefusal` holds the mapping of a failed `shed.Step` in `stepCmd`: a locked-check refusal and a busy shed map to the spec's busy kind,
the busy shed's message replaced by the spec's busy message when one is set; any other error maps to `KindProducer` with its own text.
`stepCmd` calls it where the three branches stand, after the `AfterStep` hook, and passes its answer to `refuse`, or to `fail` for the producer kind so the transient class and refusal kind are read from the error as today.

`decideChildStop` holds `stepUntilStop`'s judgement of one child's result.
`childFacts` carries whether the child's envelope was a success, its `continue` flag, whether it paused on a condition reason, whether a full envelope came back,
its kind and transient class, whether the loop already re-stepped, and, once read, whether the loop leaves that class to the driver.
It answers: continue, halted, stopped on a condition, busy, check the driver's class, re-step, error, or interrupted.
It answers to check the driver's class for every full error envelope that is not busy, whatever its transient class and whether the loop re-stepped, since `stepUntilStop` calls `LoopSpec.LeavesToDriver` there today.
`stepUntilStop` asks it after each child, calls `LoopSpec.LeavesToDriver` when it answers to check the driver's class, and asks again;
a nil `LoopSpec.LeavesToDriver` reads as not left to the driver, so the closure is called only when it is set, as today;
the pid writes, the `loopRestep` record on `obj` and the warnings stay in `stepUntilStop` at their places.
The status-file read branch at the top of the loop is no part of this mapping and stays as it is.
`loop.go` stays on `cmd/lym/daemonwakeups_test.go`'s wait-file list and loses no wait.
`internal/shedverbs/loop.go` ends at or under 1000 lines (985 at the merge base):
the judgement leaving `stepUntilStop`, and `isConditionReason`, which serves only the judgement's facts and moves to `steprules.go`, pay for the ask-and-act loop and the facts fill.

Both tests are `tier0` tables, `t.Parallel`, about 0.05 seconds each in one `tier0` run.
`TestStepRefusal` rows: a locked-check refusal, a busy shed with and without a busy message, and a producer error.
`TestDecideChildStop` rows: one per answer, plus a transient class already re-stepped and a class left to the driver, each read after the driver's class was checked.
The step verb's refusals before any step, of an arbiter attempt outside the loop, an unarmed loop, an invalid loop id and a missing `BuildShed`, are single conditions over flags with no read between them;
they stay inline, and `TestLoop_RefusalsBeforeAnyStep` keeps proving them.

**ImpactSummary:** Two functions of the step verb and the loop call new pure functions; envelopes, exit codes, the step record and the loop's stops are unchanged.
