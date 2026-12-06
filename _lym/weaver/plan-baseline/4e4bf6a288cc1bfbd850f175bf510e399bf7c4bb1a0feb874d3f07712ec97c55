# Card 10 — dobby-autonomy-wiring

**Create:**
- `plan:internal/beamcli#dobbyAutonomy` -> `func dobbyAutonomy(prime, worktree *lymcwd.Location, geom dobbyengine.Geometry, autonomy *runAutonomyStamps, record dobbyengine.EventRecorder, runs func() ([]dobbyengine.RunView, error)) (*autonomyengine.Module, error)`
- `plan:internal/beamcli#handRunLine` -> `func handRunLine(module *autonomyengine.Module, kind autonomyengine.Kind, direct func(ctx context.Context, slug, line string) error) func(ctx context.Context, slug, line string) error`
- `plan:internal/beamcli#handDobbyLine` -> `func handDobbyLine(module *autonomyengine.Module, kind autonomyengine.Kind, direct func(ctx context.Context, line string) error) func(ctx context.Context, line string) error`
- `plan:internal/beamcli#TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule` -> `func TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule(t *testing.T)`

**Edit:**
- `internal/beamcli#hubDobbyDepsStarting`
- `internal/beamcli#knockOffDeps`
- `internal/beamcli#TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy`
- `internal/beamcli#TestHubDobbyDeps_PrimeTidyShuttle`
- `internal/beamcli#TestHubDobbyDeps_PrimeTickEnsuresRelay`
- `internal/beamcli/doc.go`
- `internal/dobbyengine#Deps`
- `internal/dobbyengine#RunNoticeDeps`
- `internal/dobbyengine#KnockOffDeps`
- `internal/dobbyengine#TriageDeps`
- `internal/dobbyengine#IntakeDeps`
- `internal/dobbyengine#ReportDeps`
- `internal/dobbyengine#RunWatchDeps`
- `internal/dobbyengine#GateHoldDeps`
- `internal/dobbyengine/doc.go`
- `cmd/lym#fileLengthRatchet`

**Move:**
- `internal/beamcli#hubPushSummary`
- `internal/beamcli#refusedPushWayForward`
- `internal/beamcli#recordNamesTarget`

**Delete:**
- `internal/beamcli#TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone`

**Uses:**
- `plan:internal/autonomyengine#New`
- `plan:internal/autonomyengine#Module.Hand`
- `plan:internal/autonomyengine#Module.Tick`
- `plan:internal/autonomyengine#Sender`
- `plan:internal/autonomyengine#PathsAt`
- `plan:internal/autonomyengine#ReadTick`
- `internal/beamcli#runAutonomyStamps.readLevel`
- `internal/beamcli#dobbyEventRecorder`
- `internal/beamcli#hubTriageDeps`
- `internal/beamcli#hubIntakeDeps`
- `internal/beamcli#startPrimeOrch`

**Intent:** Run the module in every dobby and hand it each of the dobby's lines to the orch in place of posting them (D1, D2).

`dobbyAutonomy` builds the dobby's module:
its creel client is `creelcli.NewScopedProgramClient(worktree, geom.Slug, autonomyengine.ProgramName)`, signing as `<shortname>:AUTONOMY` for the prime and `<shortname>:<slug>:AUTONOMY` for a beam;
`Orch` resolves `orchroute.From(worktree, orchcli.OrchLive)`, the orch the dobby's lines reach today;
`Level` reads a run slug through `runAutonomyStamps.readLevel`, and the empty slug through the dobby worktree's `beam.autonomy`, each with whether it read;
`Runs` lists the slugs of `runs`; `Record` is `record` with the module's sender as actor; `StencilsDir` is the hub's stencils directory and `Paths` is `autonomyengine.PathsAt(worktree.AnchorPath())`.

`hubDobbyDepsStarting` builds the module once and wraps every seam the dobby posts to the orch through, keeping the seam's current post as the item's `Direct`, so at `off` each line goes as today:
`RunNotices.Post` (run notice), `KnockOff.Orch` (chase), `GateHolds.Post` (gate hold), `RunWatch.Post` (run watch), `Report.Post` (report), `Notice` (notice), `Triage.Post` (triage) and, on the prime, `Intake.Post` (intake).
`handRunLine` and `handDobbyLine` adapt the two seam shapes; the triage, intake and run-watch seams, whose shapes differ, wrap in closures in `hubDobbyDepsStarting`.
The run-watch closure answers `(false, nil)` for an error `errors.Is` reads as `dobbyengine.ErrNoOrchStrand`, as its post answers no orch strand today, so the run watch keeps the line owed and counts no failed attempt.
The triage closure keeps the triage line's receiver: it refuses while the orch of the dobby's own worktree is not live, as today, and sets the item's `Orch` to that orch's strand (`orchcli.OrchStrandOf(worktree)`), never a walk up the chain,
so the notes stay fresh for a later tick while that orch is down.
The piecer's and the triage agent's hand-ons and settles go through these seams already, so they reach the module too.
`hubTriageDeps` and `hubIntakeDeps` keep their signatures; their `Post` is wrapped after they return.
Every dobby's `Deps.Tick` runs the module's `Tick`: the prime's joins it with its current work, and a beam's runs it alone.
A failed module tick is logged once per episode and never fails the dobby's tick, so a creel daemon that does not answer holds up no other step.

At `none`, `Hand` sends a dobby line through its `Direct` post, which reaches `orchcli`'s `postNotice`; card 6 applies the reroute rule there to any post with a run tag, and the rule reads the level again.
A level that changes between `Hand`'s read and the rule's read can therefore route a `Direct` line to the module, which forwards it as a run post under the new level.
This path is accepted: the orch still receives the line once, and nothing is settled without the instruction of the item's row.

The run-watch and chase posts carry the run's tag: `RunWatch.Post` and `knockOffDeps`' `Orch` pass `PostTags{Run: slug}`, still with no topic, so no notice replaces an unread one and a run's teardown drops them.
The comment above `RunWatch.Post` in `hubDobbyDepsStarting` and the one above `Orch` in `knockOffDeps` each say that the post carries its run's tag and no topic,
so no notice replaces an unread one, and the run's teardown drops it unread.
The doc comments of `dobbyengine`'s seams that say their line is posted to the orch
(`Deps.Notice`, `RunNoticeDeps.Post`, `KnockOffDeps.Orch`, `GateHoldDeps.Post`, `TriageDeps.Post`, `IntakeDeps.Post`, `ReportDeps.Post`, `RunWatchDeps.Post`)
say instead that the hub wiring hands the line to the dobby's autonomy module, which sends it on to the orch; `RunWatchDeps.Post`'s says the line carries its run's tag.
`dobbyengine/doc.go`'s definition of "the nearest live orch", which says the hub wiring sends the dobby's lines there,
says instead that the hub wiring hands each line to the dobby's autonomy module, which sends it on to that orch;
so every passage that names that orch as a line's destination reads through the module.
Its passages on `Deps.Notice`, `Triage.Post` and the knock-off's `Orch` say the same: the hub wiring hands the line to the autonomy module.
`beamcli/doc.go` gains a paragraph on the module's wiring.

`internal/beamcli/dobbydeps.go` sits at its `PATTERN-file-length` ratchet entry, which a listed file may never pass.
So `dobbyAutonomy`, `handRunLine` and `handDobbyLine` go in a new `internal/beamcli/dobbyautonomy.go`,
and `hubPushSummary`, `refusedPushWayForward` and `recordNamesTarget` move from `dobbydeps.go` to a new `internal/beamcli/dobbypushsummary.go`, which offsets the seam wrapping this card adds to `dobbydeps.go`.
`fileLengthRatchet` lowers `dobbydeps.go`'s entry to that file's count after this card.

Tests:
`TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` (tier1) carries D1's acceptance, since the hand-off is wired here (see the overview's Shared Decisions).
- Its rows at `off` keep today's expected mails.
- Its rows at `halts` and `full`, and the refused value, whose unread `autonomy-route` column is `full`, now expect one mail per line from the module's sender, `<shortname>:AUTONOMY` or `<shortname>:task1:AUTONOMY`, opening `[autonomy] <kind> task1:`.
- For the run notice, the dead driver's line, the named file's quote holds the line without its stamp, and its first line reads `kind: run-notice; verdict: orch` at `halts` and `full`.
  For the refused value it reads `kind: run-notice; verdict: operator`, since the `resume` row's unread column is `off`, whose verdict is `operator`.
- The refused row's later posts: the watch line under the fixed value `off` keeps its stamped mail from the dobby, and the watch line under the value refused again now arrives as an `[autonomy] run-watch task1:` mail from the module.
- Its second subtest, `RunListingPostsARefusedAutonomy`, keeps its refusal mail and now expects the watch line under the refused value as an `[autonomy] run-watch task1:` mail from `<shortname>:AUTONOMY`.
- The journal check now expects each watch line's run tag to be `task1` and its topic empty.
`TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule` (tier1) replaces `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone`, whose name and nil-tick check the beam's module makes false.
It keeps that test's checks of the prime's pushers and of the run read's pusher, over a hub whose prime orch `startPrimeOrch` makes live on an in-process creel daemon,
and adds that the prime's and the beam's `Tick` each return nil, ask for no pusher from the beam, and leave a tick record `autonomyengine.ReadTick` finds under their worktree's `PathsAt`.
`TestHubDobbyDeps_PrimeTidyShuttle` and `TestHubDobbyDeps_PrimeTickEnsuresRelay` drop their check that a beam's `Tick` is nil (`internal/beamcli/dobbydeps_integration_test.go:136` and `:416`);
their prime `Tick` calls still answer as they check today, since a module tick that cannot reach creel under go test is logged and fails no tick.

**ImpactSummary:** Every dobby-to-orch seam is wrapped in one wiring function, and dobbyengine's seam comments and package doc follow; three push-summary functions move out of `dobbydeps.go`; at `off` each line still posts through its current poster, and four beamcli tests update for the module's mail and the beams' ticks.
