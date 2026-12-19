# Card 19 — shedverbs-waiter-rules

**Create:**
- `internal/shedverbs/waitrules.go`
- `plan:internal/shedverbs#exitFacts` -> `type exitFacts struct`
- `plan:internal/shedverbs#exitEvidenceKind` -> `type exitEvidenceKind int`
- `plan:internal/shedverbs#decideExitEvidence` -> `func decideExitEvidence(facts exitFacts) (exitEvidenceKind, []string)`
- `plan:internal/shedverbs#TestDecideExitEvidence` -> `func TestDecideExitEvidence(t *testing.T)`
- `plan:internal/shedverbs#TestJudgeSnapshot` -> `func TestJudgeSnapshot(t *testing.T)`

**Edit:**
- `internal/shedverbs#loopExitEvidence`
- `internal/shedverbs#unmarkedExitCause` -> `func unmarkedExitCause(kind exitEvidenceKind) string`

**Uses:**
- `internal/shedverbs/doc.go`
- `internal/shedverbs#judgeSnapshot`
- `internal/shedverbs#currentBootID`

**After:**
- `17-shedverbs-rig`

**Intent:** Move the waiter's judgement of a gone loop's exit into a pure function (D2), and give the snapshot judgement, already pure in `judgeSnapshot`, its table.

`internal/shedverbs/waitrules.go` (new) declares `exitFacts`, `exitEvidenceKind` with its named constants, and `decideExitEvidence`.
`exitFacts` carries the loop's marks from its log, the prefix of its reconciliation marks, whether the log holds its starting mark,
and, once read, the boot id the loop started in, the machine's boot id now, and whether that id could be read.
`decideExitEvidence` returns the kind and the reconciliation marks it set apart:
exit recorded; not recorded since the log holds no start mark; read the boot id; or unmarked, with the machine booted since, not booted since, or either id unknown.
It makes no file call and holds no duration literal or `MS` or `Ms` constant.

`decideExitEvidence` answers to read the boot id for every unmarked exit, the recorded boot id empty or not, since today `unmarkedExitCause` reads it on that branch before it looks at the recorded id.
`loopExitEvidence` reads the log first, as today, asks the function, reads the boot id through `currentBootID` when it answers to read it, and asks again;
it then builds the same clauses as today, the output excerpt included.
`unmarkedExitCause`, whose one caller is `loopExitEvidence`, no longer reads the boot id: it takes the unmarked kind and returns the same clause as today for each of the three.
`loopwait.go` stays on `cmd/lym/daemonwakeups_test.go`'s wait-file list and loses no wait.

Both tests are `tier0` tables, `t.Parallel`, about 0.05 seconds each in one `tier0` run.
`TestDecideExitEvidence` rows: an exit mark recorded; only reconciliation marks; no start mark; booted since; not booted since; boot id unreadable; recorded boot id empty.
`TestJudgeSnapshot` rows build a `loopFollow` and a `loopSnapshot` and assert `judgeSnapshot`'s result and stop flag, one row per branch of its body:
the delivered-record end, which retires the wait; the teardown mark that ends every wait; an unfollowed free lock, which redecides;
a held lock that adopts a replacing loop after the spawn exited; the waiter's own spawn still starting; the adoption of a record or envelope on a free lock;
the loop that exited early; and a live loop still running.
The unchanged-snapshot check sits in the caller and gets no row.

**ImpactSummary:** Two functions of the waiter call a new pure function; every stop detail clause and every read keeps its text and order.
