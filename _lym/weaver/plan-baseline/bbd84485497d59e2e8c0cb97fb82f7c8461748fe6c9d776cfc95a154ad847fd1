# Card 12 — farm-server-seams

**Create:**
- `cmd/lym/farmjob.go`
- `plan:cmd/lym#gateJobs` -> `type gateJobs struct`
- `plan:cmd/lym#gateJobs.Run` -> `func (gateJobs) Run(ctx context.Context, job farmjob.Job, output io.Writer) farmwire.RunResult`
- `plan:cmd/lym#gateJobs.RemovePrebuilt` -> `func (gateJobs) RemovePrebuilt(path string) bool`
- `plan:cmd/lym#gateJobs.IsPrebuiltHold` -> `func (gateJobs) IsPrebuiltHold(path string) bool`
- `cmd/lym/farmjob_integration_linux_test.go`
- `plan:cmd/lym#TestFarmJobs_TheStandInAnswersAsTheGateDoes` -> `func TestFarmJobs_TheStandInAnswersAsTheGateDoes(t *testing.T)`
- `internal/farmserve/toolfloors.go`
- `plan:internal/farmserve#ToolFloors` -> `type ToolFloors struct`
- `internal/farmserve/runslot.go`
- `plan:internal/farmserve#takeRunSlot` -> `func takeRunSlot(dir string) (path string, release func() error, err error)`
- `plan:internal/farmserve#UseLanguages` -> `func UseLanguages(languages farmlang.Table)`

**Delete:**
- `internal/farmserve#wireResult`
- `internal/farmserve#TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock`

**Edit:**
- `internal/farmserve#Options`
- `internal/farmserve#BuildID`
- `internal/farmserve#serveStored`
- `internal/farmserve#prepareRAMRoot`
- `internal/farmserve#RunnerOptions`
- `internal/farmserve#runRequest`
- `internal/farmserve#RunInit`
- `internal/farmserve#ramRoot`
- `internal/farmserve#ramRoot.peerAt`
- `internal/farmserve#ramRoot.trim`
- `internal/farmserve#peerRoot`
- `internal/farmserve#peerRoot.storeItems`
- `internal/farmserve#removeItem`
- `internal/farmserve#serverToolchains`
- `internal/farmserve#serverDependencyKinds`
- `internal/farmserve#language`
- `internal/farmserve#farmLanguages` -> `func farmLanguages(table farmlang.Table) []*language`
- `internal/farmserve#servedLanguages`
- `internal/farmserve#receiveDependencies`
- `internal/farmserve#npmLockDirName`
- `internal/farmserve#uvLockDirName`
- `internal/farmserve#cargoLockDirName`
- `internal/farmserve#uvLockDependencies.cacheItems`
- `internal/farmserve#uvLockDependencies.markUsed`
- `internal/farmserve#machine`
- `internal/farmserve#machine.state`
- `internal/farmserve#machine.provision`
- `internal/farmserve#machine.toolBelowFloor`
- `internal/farmserve#lackingPackages` -> `func lackingPackages(hello farmwire.Hello, named []string, floors ToolFloors) []string`
- `internal/farmserve#incomingRelease.checkPlugin` -> `func (r *incomingRelease) checkPlugin(tempDir func() (string, error)) error`
- `internal/farmserve#connection.receivePlugin`
- `internal/farmserve#runProgress`
- `internal/farmserve/doc.go`
- `internal/farmserve#LackingPackages`
- `internal/farmserve_test#TestMain`
- `internal/farmserve_test#TestLackingPackages`
- `internal/farmserve_test#options`
- `internal/farmserve#TestKindRegistries_CoverEveryDeclaredKind`
- `internal/farmserve#TestTrimRemovesEveryKindOfItem`
- `internal/farmserve#tarballFiles`
- `internal/farmserve#updaterIn`
- `cmd/lym#runFarm`
- `cmd/lym#farmServeOptions`
- `cmd/lym#farmRunAttempt`

**Uses:**
- `internal/gaterun#Attempt`
- `internal/gaterun#RunAttempt`
- `internal/gaterun#RemoveUnheldPrebuilt`
- `internal/gaterun#PrebuiltHoldSuffix`
- `internal/buildvcs#StampFlags`
- `internal/toolfloor#CheckGit`
- `internal/durfmt#FormatSeconds`
- `plan:internal/gateslot#FarmFacts`
- `plan:lymnet/testkit/farmstart#Jobs`
- `plan:lymnet/testkit/netkit#ShippedFarmLanguages`

**After:**
- `7-farm-language-facts`
- `10-job-interface`
- `11-farm-starter`

**Intent:** Cut the farm server loose, in place, from `gaterun`, `gateslot`, `langtable`, `buildvcs`, `toolfloor`, `durfmt` and `lymtemp`, so that the later move changes import paths and base packages alone.

The job interface:

- `RunnerOptions.Jobs` and `Options.Jobs` carry it.
  `runRequest` resolves the toolchain, prepares the run and composes the base environment and the final overrides as today, then hands one `farmjob.Job` to `Jobs.Run`.
  Its crash report copy and `ExtraToolchains` are laid over the returned result.
- `cmd/lym`'s `gateJobs` builds a `gaterun.Attempt` from the job, with `TierOnlyLogs` on, the final set as `gaterun.FinalEnv` and the stamp flags from the job's revision.
  It maps the `AttemptResult` to the result frame as the deleted `wireResult` did.
  `RemovePrebuilt` is `gaterun.RemoveUnheldPrebuilt`, and `IsPrebuiltHold` tells `gaterun.PrebuiltHoldSuffix`.
- `ramRoot` and `peerRoot` carry the interface for the trim.
  `ramRoot.trim` removes a prebuilt binary through it, and `removeItem` loses that kind.
  A hand-built `ramRoot` with no `Jobs` is for a test whose root holds no prebuilt binary: the interface is asked about such a file alone.

The run's slot: `takeRunSlot` is the farm layer's counterpart of the slot pool.
It holds an exclusive lock on `slot-1.lock` in the run's pool directory, and `runRequest` names that file in `farmwire.GateSlotEnv`.
It writes no holder record, since a run's tree lies in no hub and no reader looks for one there.
The farm's slots across runs stay the scheduler's.

Plain data in place of lym's readers:

- `UseLanguages` hands the process its language facts once, ahead of any mode.
  `servedLanguages` reads them and panics when none were handed in, a fail-loud wiring guard.
  `runFarm` calls it with `gateslot.FarmFacts(langtable.Shipped())`, so the farm still runs exactly the rows of its own build's table.
  Both registries are keyed by `farmlang`'s kinds.
- `Options.Floors` holds lym's git and tmux floors, which `farmServeOptions` fills from `toolfloor.GitFloor` and `toolfloor.TmuxFloor`.
  `toolfloors.go` parses a version line and compares it, admitting a line that does not parse, and words the failure as `toolfloor.FloorError` does.
  An empty floor refuses no version, so a hand-built `Options` that names none tests no floor.
- `Options.TempDir` and `RunnerOptions.TempDir` return the process's temp directory; `cmd/lym` passes `lymtemp.Dir`.
  So a nested `lym` in a run still shares the run's temp root, which keeps its tmux socket paths within the system's limit.
  A nil function is an error where a temp directory is needed, never the system's own:
  a push is then dropped with that cause, and a run ends with no result.
- `BuildID` is `lymrelease.FileSHA256`, `RunInit` strips `farmwire.GateProcessEnv`, and `runProgress` formats a span itself.

`TestMain` hands in `netkit.ShippedFarmLanguages()`.
`TestKindRegistries_CoverEveryDeclaredKind` ranges `farmlang`'s kind lists, `TestLackingPackages` passes the floors, `TestTrimRemovesEveryKindOfItem` takes `farmstart.Jobs`, and `updaterIn` sets `TempDir`.
The trim test names its hold file with the stand-in's `.hold` suffix in place of `gaterun.PrebuiltHoldSuffix`, which has that value, so the file imports no `gaterun`.
`tarballFiles` keys its `LayoutOf` call by `farmlang`'s constant of the npm lock kind.
`options`, the builder of `TestRun`'s servers, sets the floors `2.43.0` and `3.4` and `TempDir`, so its row of a git below the floor still refuses.
`TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` goes: it would compare the handed-in facts with themselves,
and `TestFarmLanguageFacts_MatchTheShippedTable` in `cmd/lym` holds that the facts are the shipped rows that own a farm block.
None of these tier0 tests gains a case.

`cmd/lym/farmjob_integration_linux_test.go` is tier1 and holds the contract of the job interface's stand-in.
`TestFarmJobs_TheStandInAnswersAsTheGateDoes` runs the same jobs through `farmstart.Jobs` and through `gateJobs`, and compares the two `farmwire.RunResult` values and the outputs.
It zeroes the timings first, and compares of `Refusal` only whether each side names one, since each words its own.
The jobs, as rows:

- a passing command that prints the variables its overrides set, unset and append to;
- a command that exits 7, with a second command that must not run;
- a command a crash signal ends;
- two passing commands, with whether `FirstPassed` ran before the second;
- a command that outlives the job's timeout;
- a command whose directory is missing, for which both name a refusal and neither says it started.

It also asks both, over one store directory, to remove a held and an unheld prebuilt binary and to name the hold file.
Last it hands the stand-in alone a job with a guard on and one with a prebuild, and finds a refusal and no output,
so no test of the module ever passes on a guard the stand-in left out.
Each row makes its tree a repository of its own, since `gaterun` lists untracked files there.

**ImpactSummary:** The farm modes get their jobs, languages, floors and temp directory from `cmd/lym`; what a run gets, prints and returns stays the same.
