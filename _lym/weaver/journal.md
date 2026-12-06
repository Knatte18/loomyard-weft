## Batch 01-autonomy-route-row, attempt 1

The comment linter rejects a doc comment line over its length limit, so keep an `Action` constant's doc comment short.

Reads:
- `internal/stopclass/actions.go` lines 100-170: Action constants, actionRow, and actionOrder.
- `internal/stopclass/actions.go` lines 325-350: The tail of actionTable, where a new row goes.
- `internal/stopclass/stopclass_test.go` lines 150-200: TestDecide_ActionRows rows and its assertion loop.
- `docs/overview.md` lines 2318-2326: The end of the rendered autonomy table between its markers.

## Batch 02-autonomy-tick-record, attempt 1

The comment linter (`lym loom lint-comments`) rejects comment lines over its length limit and sentences wrapped mid-clause; the gate's cold fixer reflowed them, so write one sentence per line.
Card 5's `RunPostReceiver` takes any worktree location and resolves the prime itself through `orchroute.Prime`; card 6 can pass the caller's own location.
Tier0 and tier1 tests in `internal/dobbyengine` and `internal/orchroute` call `tiergate.Require` first.
`internal/autonomyengine` has its own `testmain_test.go` running under `tmuxkit.Main`.

Reads:
- `internal/orchroute/walk.go` lines 112-175: Destination, From, FromPair and Asker, the walk whose receiver RunPostReceiver reroutes.
- `internal/orchroute/asker_integration_test.go`: TestAsker's hubforge setup with a beam and pairs, the model for the tier1 test of RunPostReceiver.
- `internal/hubgeom/autonomy.go` lines 49-110: AutonomyQuietly and the level lookup, which reads unread (the row's unread column) on a failed read.
- `internal/dobbyengine/knockoff.go` lines 650-700: chaseLine, the chase line renderer whose question case now uses questionChaseOpeningFormat.

## Batch 03-creel-program-held-questions, attempt 1

The comment linter (`lym loom lint-comments`) rejects a sentence wrapped over two comment lines; the gate's cold fixer reflowed three of mine, so write one sentence per line.
`Store.Forward` now lives in `internal/creelengine/forward.go`, and `LogEntry`, `LogFilter` and `Store.Log` in `internal/creelengine/log.go`.
`internal/creelengine/verbs.go` sits at 1535 lines in the ratchet, so card 4's sweep verb for marks and its fallback move go in `chase.go` or `sweep.go`, never in `verbs.go`.
`PostTags.Fallback` is stored only when it names a strand and the receiver is a program (`storedFallback` in `chase.go`).
`isOpenQuestion` counts a program-held question that carries a `Fallback`, so the sweep's asker-gone settle also covers a rerouted question.
`SettleUnanswered` takes its strand listing before the store mutex, as the chase steps do.

Reads:
- `internal/creelengine/chase.go` lines 36-70: The unanswered reasons, isOpenQuestion, isChaseable and storedFallback.
- `internal/creelengine/chase.go` lines 255-320: settleUnansweredLocked, noticeUnansweredLocked and the new Store.SettleUnanswered.
- `internal/creelengine/verbs.go` lines 100-125: PostOptions and PostTags, where Fallback sits.
- `internal/creelengine/verbs.go` lines 235-275: storePost, which writes the posted record with its tags.
- `internal/creelengine/fold.go` lines 530-580: pool.applyPosted, which folds a record's tags into a Message.
- `internal/creelengine/server.go` lines 383-460: daemon.dispatch, whose post case copies the request's tags and where each verb is served.
- `internal/creelengine/awaitsreply_test.go`: TestStore_AwaitsReply, TestStore_OpenQuestions, TestStore_SettleUnanswered and the postRerouted helper.

## Batch 04-creel-fallback-sweep, attempt 1

The gate's cold fixer reworked `TestScheduler_FallbackMovesAStaleProgramHeldPost`:
a move wakes the sweep and resets its wait to the base, so the sweep's waits are no fixed 30 then 50 seconds.
The test steps the sweep until the clock passes the bound, never by a counted number of steps.
A strand client's `mark-held` is refused at the claim outside a strand pane, before dispatch, so the strand refusal is asserted at `Store.MarkHeld`.
The `TestDaemon_Protocol` subtest is `MarkHeldIsServedToAProgram`.
A mark is journaled as `marked` but folded with no log entry, so the log lists only `fell-back`.
Retention carries a mark in `record.MarkedAt`; `Message.Marked` holds it.
`Store.fallBack` (locks, used by `sweepOnce`) and `Store.fallbackPending` (used by `sweepNeeded`) sit in `fallback.go` beside the planned symbols.
A program-held read question is not carried by retention (`carriedMessage`), so its mark is not either.

Reads:
- `internal/creelengine/sweep.go` lines 117-190: sweepOnce, sweepNeeded and sweepSubjects, where the fallback pass and its wake condition hook in.
- `internal/creelengine/fold.go` lines 377-480: pool.apply's event switch, where eventMarked and eventFellBack fold.
- `internal/creelengine/fold.go` lines 788-862: pool.carryRecords, which carries Marked as MarkedAt.
- `internal/creelengine/server.go` lines 383-460: daemon.dispatch, where VerbMarkHeld is served.
- `internal/creelengine/deliver_test.go` lines 27-66: start, sweepStep and sweepLast, the fake-clock helpers for sweep tests.
- `internal/creelcli/daemon.go` lines 75-120: serveDaemon and the new daemonOptions.

## Batch 06-run-post-reroute-callers, attempt 1

`parentReceiver` moved out of `internal/creelcli/cli.go` into the new `internal/creelcli/parentreceiver.go`, so cli.go shrank under the cap.
`orchcli.postNotice` resolves the orch first, applies `orchroute.RunPostReceiver`, then hands the resolved receiver to `notifyPrime` unchanged; `PostAsProgram` applies the rule the same way.
`startHubOrchDaemon` and `startCreelDaemon` in `internal/orchcli/pushnotifier_integration_test.go` take extra live strand names, for a test that needs a beam orch live beside the prime's.
A program client in a creel test is refused when the process is listed as a non-orch pane: list the process as the orch's pane for the module client's reads, and as the worker's pane for the post and the probe.
`adoptcli.runOfSubject` maps a check subject to its run slug, empty for the board's root subject.
The comment linter rejects a sentence wrapped over two comment lines; write one sentence per line.

Reads:
- `internal/orchcli/notify.go`: the Notify functions, PostAsProgram and postNotice, where the run rule applies
- `internal/orchroute/runpost.go` lines 21-55: Receiver and RunPostReceiver
- `internal/creelcli/cli.go` lines 351-490: postCmd, whose --parent branch sets the request's Fallback
- `internal/creelcli/cli_test.go` lines 813-853: the post --parent subtest of TestCreelCLI, the model for the module subtest
- `internal/orchcli/notifyhalt_integration_test.go`: TestNotifyHalt_CarriesTheRunsAutonomy with its beam-orch and module case

## Batch 07-autonomy-forward-file, attempt 1

The comment linter rejects a sentence wrapped over two comment lines and a long comment line; the gate's cold fixer reflowed four of mine, so write one sentence per line.
`Item.Direct` is `func() error` and `Item.Orch` is `func() (strand string, recorded bool)`; card 9 and card 10 build against these.
`Item.ID` is `int64`, the creel message id type.
`instructionOf` returns an `instruction` holding `label`, `verdictStencil` and `kindStencil`; `export_test.go` exposes `WriteForward`, `InstructionOf` and the `Instruction` alias.
A forward file's instruction frame fills `kind_rules` from the kind stencil and `slug` as an optional marker, through `stencil.FillOptional`; a blank slug renders nothing.
The stencil family is `contracts/stencils/autonomy/`, and `stencilstore.RelPath` derives it from the name's first token.
The `autonomy-reply` stencil takes one marker, `author`; the relay card fills it.

Reads:
- `contracts/stencils/stencils.go` lines 1002-1190: The last stencil vars and the entries registry, where a new stencil's embed variable and row go.
- `internal/orchcli/notify.go` lines 98-125: StampAutonomy and the notice functions around it.
- `internal/stencil/stencil.go` lines 17-84: Fill, FillOptional and FillWith, the marker rules for a required and an optional marker.
- `contracts/stencils/parentdirective_test.go`: The scans over every stencil body: the edit rule restatement, the unbounded ask-the-operator sentence and the opening-stencil markers.
- `contracts/stencils/engineterms_test.go` lines 28-50: The closed list of Claude-only terms a stencil may not name.

## Batch 09-autonomy-module, attempt 1

The module is in `module.go` (Deps, Module, Hand, dispatch), `mailbox.go` (Tick and the mailbox read) and `relay.go` (relay record, relay, settleForwards).
`Deps.Runs` is `func() []string` and `Deps.Level` is `func(slug string) (stopclass.Level, bool)`; `Deps.Orch` is `func() (string, bool)`.
A strand in `TestModule_RelaysAQuestionThroughTheOrch` must be a `creelfake.HookStrand`, or creel types the forward into the pane and reads it before the test does.
The test steps the chase clock until the forward's `unanswered` event shows, never by a counted number of steps.
The comment linter rejects a sentence wrapped over two comment lines; write one sentence per line.
Card 10 wires `Deps` in `internal/beamcli`; `*creelcli.GoClient` satisfies `Creel` as is.

Reads:
- `internal/creelengine/deliver_test.go` lines 27-66: start, sweepStep and the fake-clock helpers the module test copies.
- `internal/creelengine/chase.go` lines 140-235: The chase clock: ageChases, stepChases and the chaser's two chases before a no-reply settle.
- `internal/creelengine/fallback.go` lines 20-70: Store.MarkHeld and the fallback candidate rule.
- `internal/creelcli/goclient.go` lines 95-215: The GoClient calls the Creel interface mirrors.

## Batch 10-dobby-autonomy-wiring, attempt 1

The card gate's cold fixer trimmed the `lym creel post` help in `internal/creelcli/cli.go` (over the 2000-byte help cap)
and made `TestDobby_ReexecsOntoAReplacedBinary` start the in-process creel daemon through `beamcli.StartCreelDaemon` in `internal/beamcli/export_test.go`:
a dobby's module now connects to creel at its tick, so a test that ticks a dobby without a daemon leaks a spawned one.
Any later test that builds `hubDobbyDeps` and ticks it needs `startCreelDaemon` first.
The module's `Deps.Runs` answers the last listing that succeeded when a listing fails (`lastListedRunSlugs`), since an empty answer would settle every forwarded question as "run gone".
A dobby line's `Item.Sender` is empty, so a forward file's quote opens "Message from , quoted as data".
A test that makes the module write a forward file seeds the hub's stencils with `stencilkit.SeedInto(t, fabriclayout.StencilsDir(hubPath))`.
`dobbydeps.go` sits at 1424 lines, its ratchet entry in `cmd/lym/filelength_test.go`.

Reads:
- `internal/beamcli/dobbydeps.go` lines 412-700: hubDobbyDepsStarting, where the module is built and every seam's post is wrapped
- `internal/beamcli/dobbynoticestamp_integration_test.go`: TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy over a hub with a live prime orch on an in-process creel daemon
- `internal/autonomyengine/module.go`: Deps, Module.Hand and dispatch, the module's seams and its per-item decision
- `internal/autonomyengine/forward.go` lines 32-64: writeForward, the forward file's first line, instruction and quoted original
