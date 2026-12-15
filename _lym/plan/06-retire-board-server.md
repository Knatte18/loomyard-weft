# Card 6 — retire-board-server

**Edit:**
- `internal/boardcli#Command`
- `internal/boardcli#openCommand`
- `internal/boardcli#refuseRunAgent` -> `func refuseRunAgent(strandName string) error`
- `internal/boardcli#refuseBoardVerb` -> `func refuseBoardVerb(location *lymcwd.Location) error`
- `internal/boardcli_test#TestServeOpenRefusals`
- `internal/boardcli_test#TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`
- `internal/boardcli/doc.go`
- `internal/boardengine_test#TestRenderBoardData`
- `internal/boardengine/doc.go`
- `internal/hubview#TestHardenFileGrantsOnlyTheOwner`
- `cmd/lym#fileLengthRatchet`
- `cmd/lym#unboundedWaitFiles`
- `cmd/lym#removedVerbs`
- `pattern/PATTERN-daemon-wakeups.md`
- `docs/overview.md`
- `docs/hub-view.md`

**Delete:**
- `internal/boardcli#openStartBound`
- `internal/boardcli#openPollInterval`
- `internal/boardcli#openProbeTimeout`
- `internal/boardcli#serveCommand`
- `internal/boardcli#runServe`
- `internal/boardcli#serveOptions`
- `internal/boardcli#productionOpenDeps`
- `internal/boardcli#openDeps`
- `internal/boardcli#openDeps.awaitServer`
- `internal/boardcli#openDeps.answeringState`
- `internal/boardcli#openResult`
- `internal/boardcli#runOpen`
- `internal/boardcli#openerFailure`
- `internal/boardcli#spawnServer`
- `internal/boardcli#waitOnOpener`
- `internal/boardcli/opener_linux.go`
- `internal/boardcli/opener_windows.go`
- `internal/boardcli/open_test.go`
- `internal/boardcli/serveopts_test.go`
- `internal/boardserve/doc.go`
- `internal/boardserve/owneronly_other.go`
- `internal/boardserve/owneronly_windows.go`
- `internal/boardserve/run.go`
- `internal/boardserve/run_test.go`
- `internal/boardserve/server.go`
- `internal/boardserve/server_test.go`
- `internal/boardserve/state.go`
- `internal/boardserve/testmain_test.go`
- `internal/boardserve/write.go`
- `internal/boardserve/owneronly_windows_test.go`
- `internal/lymdirs#BoardServeDirName`
- `internal/boardengine#BoardRevision`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/hubview#ReadState`
- `internal/hubview/owneronly_windows.go`

**After:**
- `4-board-writes`
- `5-open-at-a-layout`

**Intent:** Point `lym board open` at the hub view's Board layout and remove the board server with its verb.
It is one card because a package no `main` reaches fails `PATTERN-test-only-code`'s guard.

**The verb.**
`openCommand` keeps its name, audience and envelope keys.
It runs `refuseBoardVerb`, then `viewcli.Open(ctx, "board", "")`, and takes the context through `clihelp.WrapRunCtx`.
The segment is one named constant in `serveopen.go` beside the verb.
Its help says that it opens the Board layout of the hub view, starting that server when none runs.
The two refusals stay, for a run agent's session and for `--board-path`; with one verb left they drop their `verb` parameter.
`refuseBoardVerb`'s nil-location text names why the refusal stands now:
`lym board open` opens the hub of a worktree, which `--board-path` does not resolve.
The refusal itself stays.
`lym board serve` is gone, so the group refuses it as it refuses any unknown subcommand.
`serveopen.go`'s header comment names `lym board open` alone and no longer names `lym board serve`,
since the `removedVerbs` scan reads every production `.go` file.
`refuseRunAgent`'s text names the hub view in place of the viewer and its server.

An older binary's board server may still run when this lands.
It exits once its binary is replaced or it idles, and `runproc` still ends its record.

**The removal.**
Every file of `internal/boardserve` goes.
`git mv` carries `owneronly_windows_test.go` to `internal/hubview/owneronly_windows_test.go` with its package clause changed,
since `hubview`'s own `hardenFile` is the same function and has no such test.
`internal/hubview/owneronly_windows_test.go` is `tier0`: its one test, `TestHardenFileGrantsOnlyTheOwner`, opens with `tiergate.Require(t, 0)`.
`BoardServeDirName` goes with its one reader; `internal/lymdirs/doc.go` does not name it.
`BoardRevision` goes too, since the long poll was its one production caller:
`TestRenderBoardData` drops its `BoardRevisionIsTheHashOfBoardJSON` row, and `boardengine`'s `doc.go` stops naming it and the viewer server.
`unboundedWaitFiles` and the bullet in `PATTERN-daemon-wakeups.md` drop `internal/boardserve/run.go`.
`removedVerbs` gains `lym board serve`, so no source, stencil or skill names it.
`docs/overview.md` drops the package's line and says under **view** that `lym board open` opens the Board layout; `docs/hub-view.md` lists the verb.
`cli.go`'s ratchet entry drops to its new line count.

**Where each deleted test goes.**

`internal/boardserve/server_test.go`, `TestServer`:

- `TransportRefusalsChangeNothing`: the Host, token and Origin checks are `hubview`'s `TestServer`'s; the JSON content type and unknown-key checks go with the JSON body.
- `PageCarriesAPolicyThatHashesItsInlineElements`, `PageHoldsEachRoute`: dropped, since no server serves `board.html`; `hubview`'s `TestServer` holds its own policy.
- `BoardReadIsTheProjection`, `LongPollAnswersUnchangedOnTheBound`, `LongPollOnABoardWithNoBoardJSONWaitsInsteadOfAnsweringAtOnce`,
  `LongPollReturnsTheNewProjectionOnAChange`, `DrainAnswersAWaiterUnchangedAtOnce`: dropped with the JSON read and the long poll, which the panel's refresh replaces.
- `PageWritesLeaveTheBoardAsTheCLICallsDo`, `EditWithTheRevisionAWriteAnsweredIsSaved`: the `tier1` `TestViewBoard_AppliesEachWriteKind` and the stale row of `TestBoardWrites`.
- `WriteThatLandedWithNoEntryToAnswerAnswersSuccessWithAWarning`: its project case is dropped, since the answer is the whole panel, which lists a project too;
  a landed write whose board then does not read is the unreadable row of `TestBoardWrites`.
- `RefusedWritesChangeNothing`, `EditOfARunTaskIsRefusedWithTheRunLocksMessage`, `StaleWritesAnswerTheFreshEntry`: `TestBoardWrites`.
- `FileRouteServesOnlyTheFilesTheProjectionNames`: `TestBoardPanel`.

`internal/boardserve/run_test.go`, `TestRun`:

- `MissingStateDirectoryReadsAsNoServerAndStaysMissing`, `HeldLockReturnsErrRunningAndWritesNothing`,
  `ServesOverLeftoversAndEndsWhenTheBinaryIsReplaced`, `IdleBoundIsMeasuredFromTheLastAPIRequest`:
  dropped with this lifecycle; `hubview`'s `TestRun` covers the one that stays.
- `ShutdownBoundEndsARequestWhoseBodyStalls`: dropped, and no `hubview` test takes its place.
  `hubview` has the same `ShutdownBound` and no read bound, so a stalled body holds one loopback connection until the server exits;
  a break there delays an exit and loses no write, since a write starts only once its whole form is read.
- `WriteInFlightCompletesBeforeRunReturns`: `TestLifecycle` and the closing row of `TestBoardWrites` hold the action hold that replaces it.
- `ExitAnswersAWaitingLongPollUnchanged`, the table of watch wakes, `EventBurstReadsTheBoardOncePerFloor`
  and `TimerDoublesFromOneSecondToEightAndResetsOnAChange`: dropped with the long poll and the board watch.

`internal/boardcli/open_test.go`, `TestRunOpen`: dropped with the sequence, since `viewcli`'s open replaces it and its own tests drive that.
`internal/boardcli/serveopts_test.go`: `TestRefuseBoardVerb`'s refusals stand in `TestServeOpenRefusals`, its passes in the `tier1` open test;
`TestProductionOpenDeps`, `TestRunServe_BesideARunningServerReportsItRunning` and `TestServeOptions` go with what they test.
The strand name `TestServeOptions` saw cleared is never set by `hubboard.Config`.

**Tests kept.**
`TestServeOpenRefusals`, `tier0`, keeps its rows for `open` and gains one that `lym board serve` is refused as an unknown subcommand.
It adds no measurable time.
`TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`, `tier1`, runs `lym board open` twice from a pair, with a state home and a shortname of its own.
It reads the server's state through `hubview.ReadState`, takes the launcher the stub opener was handed and checks that its address names `layout=board`.
It follows that address with the token and checks that `/h/<shortname>/l/board` answers 200 with a `board` tile.
The second open runs under the strand name of the hub's orch, which passes the refusal, and reports `started` false on the same address.
Its check of the server's working directory goes, since the view's server runs in its own directory.

**ImpactSummary:** Removes a package and a verb; the callers are `boardcli` alone, and `lym board open` keeps its envelope but opens the hub view.
