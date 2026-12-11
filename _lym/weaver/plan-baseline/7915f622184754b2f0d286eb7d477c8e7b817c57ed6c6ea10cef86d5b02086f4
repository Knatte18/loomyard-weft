# Card 8 — readers-carry-the-reading

**Create:**
- `plan:internal/hubgeom#cellFailures` -> `var cellFailures logger.EpisodeSet`
- `plan:internal/beamcli#runAutonomyStamps.reading` -> `func (s *runAutonomyStamps) reading(slug string) stopclass.Reading`

**Edit:**
- `internal/hubgeom#AutonomyWithRefusal` -> `func AutonomyWithRefusal(location *lymcwd.Location, slug string) (reading stopclass.Reading, refusal error)`
- `internal/hubgeom#AutonomyWithRefusalFromBoard` -> `func AutonomyWithRefusalFromBoard(location *lymcwd.Location, slug string, readTasks func() ([]boardengine.Task, error)) (reading stopclass.Reading, refusal error)`
- `internal/hubgeom#autonomyWithRefusal` -> `func autonomyWithRefusal(location *lymcwd.Location, slug string, chainOf func(*lymcwd.Location, string) (dobbyengine.TaskSettingChain, error), failed func(name string, cause error) dobbyengine.AutonomyLevel) (reading stopclass.Reading, refusal error)`
- `internal/hubgeom#Autonomy`
- `internal/hubgeom#AutonomyQuietly`
- `internal/hubgeom/doc.go`
- `internal/hubgeom_test#TestAutonomy`
- `internal/beamcli#autonomyReader`
- `internal/beamcli#setAutonomy`
- `internal/beamcli#readAutonomy`
- `internal/beamcli#runAutonomyStamps.readLevel`
- `internal/beamcli#runAutonomyStamps.readLevelInTick`
- `internal/beamcli#dobbyAutonomy`
- `internal/beamcli#heldRoundReading`
- `internal/battencli#battenCLI.driverDepsFor`
- `internal/sheddriver#Deps`
- `internal/sheddriver#goDriver.autonomy` -> `func (d *goDriver) autonomy() stopclass.Reading`
- `internal/sheddriver#goDriver.level`
- `internal/sheddriver#goDriver.acceptHeld`
- `internal/sheddriver#goDriver.landingRerunDue`
- `internal/sheddriver#goDriver.arbiterTakesHandBack`
- `internal/sheddriver#driveHaltRun`
- `internal/sheddriver#TestGoDriver_Settle`
- `internal/loomcli#loomCLI.wire`
- `internal/loomcli#loomCLI.goDriverDepsFor`
- `internal/loomcli#circlingDeps`
- `internal/loomcli#acceptHeld`
- `internal/loomcli#grantExtraRound`
- `internal/loomcli#circlingState.preRun`
- `internal/loomcli#circlingFake.deps`
- `internal/arbiterstop#RoundHeld` -> `func RoundHeld(reading stopclass.Reading, facts shedadapters.EscalationFacts) (note string, held bool)`
- `internal/arbiterstop_test#TestRoundHeld`
- `internal/autonomyengine#Deps`
- `internal/autonomyengine#Module.holdsAt`
- `internal/autonomyengine#Module.offerAnswerer`
- `internal/autonomyengine#Module.settleAnswerer`
- `internal/autonomyengine#Module.batchHeldNotice`
- `internal/autonomyengine#Module.Hand`
- `internal/autonomyengine#Module.dispatch`
- `internal/autonomyengine#Module.closingStencilOf`
- `internal/autonomyengine#Module.offerDrafts`
- `internal/autonomyengine_test#moduleWorld.newModule`
- `internal/autonomyengine_test#TestModule_HoldsARoundTheTableHoldsAtFull`
- `internal/autonomyengine_test#TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `plan:internal/dobbyengine#LookupAutonomyCells`
- `plan:internal/dobbyengine#AutonomyCells.Reading`
- `plan:internal/stopclass#Reading`
- `internal/arbiterstop/doc.go`
- `internal/autonomyengine/doc.go`

**After:**
- `4-decide-takes-a-reading`

**Intent:**
The hub's autonomy readers read the overrides at the same call as the level (D9), and every caller that asks an overridable row gets that reading.

hubgeom.
`autonomyWithRefusal` reads the level as today, then `dobbyengine.LookupAutonomyCells` over the same chain, and returns `cells.Reading(level, read)` with the refusal.
A chain that does not build gives `stopclass.Reading{Level: failed(...), Read: false}`.
When the reading holds a refused override or an unread place, it warns once per episode per worktree through `cellFailures`, naming each with its way forward from `RefusedOverride.WayForward` or `UnreadPlace.WayForward`, and recovers that episode on a clean reading.
`AutonomyWithRefusal` and `AutonomyWithRefusalFromBoard` return the reading and the refusal; the reading's `Level` and `Read` are what their level and read flag were, so an unread level still reads off with `Read` false.
`Autonomy` returns `reading.Level`, and `AutonomyQuietly` returns `reading.Level, reading.Read`, unchanged in what they answer.
`hubgeom/doc.go` says the readers hand back the reading with the cell overrides of the chain.
`TestAutonomy` (tier1) reads the reading's `Level`, `Read` and refusal where it read the three results, and gains two rows over the real chain builder:
one whose prime Bolt beam.yaml sets `autonomy_cells: {queue-move@halts: operator}`, wanting the reading's `Overrides` to carry it with the Bolt file as its source;
and one reading a task under a beam, the beam pair added with `hubforge.AddPair` and the task pair added from it as `wiringBeamRegistration` in `internal/loomcli` builds them, with board entries linking the task to the beam, whose beam's tracked beam.yaml sets `autonomy_cells: {scope-note@full: operator}`, wanting the override with the beam's file as its source.

Callers of the two re-signed readers.
`autonomyReader`, `setAutonomy`'s two read-backs, `readAutonomy`, `runAutonomyStamps.readLevel`, `runAutonomyStamps.readLevelInTick`, `battenCLI.driverDepsFor`, `loomCLI.wire`, `loomCLI.goDriverDepsFor` and `circlingState.preRun` take the reading; those that want only the level read `reading.Level` and `reading.Read`, the search `grep -rn "hubgeom.AutonomyWithRefusal" --include=*.go internal cmd`.
`runAutonomyStamps.reading` returns the reading of `slug` as `readLevel` reads it, and `readLevel` returns its level and read flag.

Seams that carry the reading.
- `sheddriver.Deps.Autonomy` becomes `func() stopclass.Reading`; nil reads `stopclass.Reading{Level: stopclass.LevelOff, Read: true}` as today.
  `goDriver.autonomy` returns it; `goDriver.level`, `goDriver.acceptHeld`, `goDriver.landingRerunDue` and `goDriver.arbiterTakesHandBack` read it and pass it to `Decide` whole.
  `goDriverDepsFor` and `driverDepsFor` set it from the reader's reading; `driveHaltRun` and `TestGoDriver_Settle` fake it from their level and read flag.
- `circlingDeps.autonomy` becomes `func() (reading stopclass.Reading, refusal error)`; `acceptHeld` passes the reading to `Decide`, and `grantExtraRound` refuses on `!reading.Read` as today, then passes `reading.Level` to `ExtraRoundOpen` and the reading to `Decide`.
  `circlingFake.deps` fakes it from `autonomy` and `unread`.
- `autonomyengine.Deps.Level` becomes `func(slug string) stopclass.Reading`; every module site reads its level from the reading and passes the reading to `Decide`, so `Module.dispatch`'s row and `Module.offerDrafts`' `release-draft` answer the resolved cell, and so do the forward-file stencils the module fills from that verdict (D9).
  `dobbyAutonomy` sets it from `hubgeom.AutonomyWithRefusal` for the dobby's own worktree and `runAutonomyStamps.reading` for a run; `moduleWorld.newModule`, `TestModule_HoldsARoundTheTableHoldsAtFull` and `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` fake it from their levels.
- `RoundHeld` takes the reading; `heldRoundReading` passes `autonomy.reading(slug)`, so an `accept-held` override or an unread override place reaches it.
  The module calls `HeldRound` only after `holdsAt` answers `lym` for `held-round-hold`, whose unread verdict is `none`, so a level that did not read never reaches `RoundHeld`.
  `TestRoundHeld` passes each row's level as a read reading.
- `loomCLI.wire`'s two Bouncer hooks pass the reading whole, so the hard-cap mark follows an `accept-held` override.

The rows closed to overrides keep their level-built readings from card 4; a beam.yaml that does not read reaches each overridable cell's narrowest verdict through these readers.
File length.
For each file `fileLengthRatchet` lists that this card changes, `internal/sheddriver/drive.go`, `internal/loomcli/wiring.go` and `internal/beamcli/dobbydeps.go`, the card keeps the file at or under its entry.
`runAutonomyStamps.reading` is written in `internal/beamcli/dobbyevents.go`, beside `readLevelOrError`, a method of the same type in package beamcli, with its imports added there and the file's header widened to cover the autonomy reader.
`readLevel` and `reading` share one read, so `tellRefusal` runs once per read.
So `dobbydeps.go` keeps `readLevel` and `readLevelInTick` at their present length or shorter and ends at or under its entry.
Where a file ends below its entry, the card lowers the entry in `fileLengthRatchet` to the new count, which the implementer measures with `wc -l`.

Beyond `TestAutonomy`'s two rows, no tier0 test widens here: each fake keeps its verdicts, and card 9 adds the override rows.
The dobby's hand-on is untested over a real hub, and that gap is bounded:
`heldRoundReading` and `dobbyAutonomy` take the reading only from `runAutonomyStamps.reading`, whose one read is `hubgeom.AutonomyWithRefusalFromBoard`'s reading that `TestAutonomy` pins with its overrides,
and they pass it on whole, so no code between the reader and `RoundHeld` or `Deps.Level` builds a reading of its own; review holds those two hand-ons.
A test that drove `heldRoundReading` would need a run awaiting at an escalated round over a real hub, a tier1 setup no existing beamcli test holds (`TestRunAutonomyStamps_PostsARefusalOncePerEpisode` drives only the refusal episode).

**ImpactSummary:** two hubgeom readers change results, with ten callers in beamcli, battencli and loomcli adapted; four seams in sheddriver, loomcli, autonomyengine and arbiterstop carry the whole reading; verdicts change only where an override or unread place is set.
