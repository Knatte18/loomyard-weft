# Card 15 — shedengine-hub-flows

**Create:**
- `plan:internal/shedengine_test#addTakeoverPair` -> `func addTakeoverPair(t *testing.T, h *takeoverHub, slug string) *takeoverHub`

**Edit:**
- `internal/shedengine_test#TestRejectedRecordsPush_ReadsTheTakeover`
- `internal/shedengine_test#TestReturnToPreviousTransition`

**Delete:**
- `internal/shedengine_test#TestOriginParentRunStatus_ReadsTheTakeover`
- `internal/shedengine_test#TestUpstreamRunUnfinished`

**Uses:**
- `internal/shedengine/doc.go`
- `internal/shedengine_test#newTakeoverHub`
- `internal/shedengine_test#takeoverHub`
- `internal/shedengine_test#TestTakeOverRun_KeepsTheStatusFileBytes`
- `internal/shedengine_test#TestReplayFinalizeCheck`

**Intent:** Cut the `tier1` git cost of `internal/shedengine` (D4, D6) by the decision record's `Added after Discussion` entry on shedengine's `tier1` rows: a row shares a hub only when it touches its own pair alone.

`addTakeoverPair` (new, in `internal/shedengine/takeoverrun_integration_test.go`, untagged support) adds a pair of slug to the hub `h` holds with `hubforge.AddPair` and returns a `takeoverHub` for it, sharing `h`'s hub and prime records.
`newTakeoverHub` stays the one place a hub is built.

`TestRejectedRecordsPush_ReadsTheTakeover` builds one hub with `newTakeoverHub` for the rows that touch only their own pair:
its rows built over `newDivergedPair`, and the three rows of `TestUpstreamRunUnfinished`, which fold into it.
Each of them adds its own pair with a slug of its own through `addTakeoverPair` instead of building a hub, and these rows run in sequence, since they share the hub.
Each row that moves the prime's records keeps a hub of its own from `newTakeoverHub`, as today, and stays parallel:
the rows built over `primeAhead`, and the case of `TestOriginParentRunStatus_ReadsTheTakeover`, which folds into it as a row.
A row that takes a second clone with `hubforge.CloneSecond` keeps a hub of its own too.
Every assertion of the folded tests moves with its row unchanged.

`TestReturnToPreviousTransition` builds one hub for its subtests, which touch only their own pair:
`KeepsTheStatusFileBytes` and each subtest over `newGivenUp` add their own pair through `addTakeoverPair`, each under a slug of its own in place of the shared `giveup` slug, and run in sequence.

`TestTakeOverRun_KeepsTheStatusFileBytes` keeps its own hub, since it commits and pushes the prime's records.
`TestReplayFinalizeCheck` stays one flow whose rows each build their own hub, since every row commits the same `endedRun` entry and asserts the hub-wide `Pull` mutations.
`TestReplayRefusesAnUnsuppliedCodec` stays as it is.
The kept names stay, since `pattern/PATTERN-run-fsm.md` names `TestRejectedRecordsPush_ReadsTheTakeover` and `TestReturnToPreviousTransition` as the holders of its rules.

Both edited tests stay `tier1`.
The hubs the own-pair rows no longer build lower the package's `tier1` git calls and processes, which end at most at its before figures (D6).

**ImpactSummary:** Two `tier1` tests of `internal/shedengine` share a hub across their own-pair rows, and two tests fold into one of them; no production code and no other package changes.
