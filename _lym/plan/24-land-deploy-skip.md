# Card 24 — land-deploy-skip

**Create:**
- `plan:internal/battenshed#rowNotifier.deploySkipped` -> `func (n rowNotifier) deploySkipped(ctx context.Context, parent string)`

**Edit:**
- `internal/battenshed#LandDeps`
- `internal/battenshed#landProducer.deploy`
- `internal/battenshed#TestLand_DeployWaitsForThePush`
- `internal/battencli#landDeps`
- `internal/testkit/envkit#nilLegal`

**Uses:**
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**Extends:**
- `internal/battenshed/doc.go`

**Intent:** D14 step 2: in Stage 1 the Land row inside an area skips `landing.deploy` with a notice naming the hand route of step 4.

`LandDeps` gains `InsideArea func() (bool, error)`; `battencli`'s `landDeps`, the production wiring, sets it to whether `areaengine.HostProc().Self()` finds the process inside an area, and nil, as `newLandFixture` and `envkit`'s wiring leave it, reads as outside; `envkit`'s `nilLegal` lists `Land.InsideArea`, so the seam tests that reflect over `LandDeps` stay as they are; so the existing rows answer the same when a gate runs them from a pane of an area.
`landProducer.deploy`, once it has found a deploy command and the parent in `landing.deploy_branches`, and before waiting for origin, returns no reason when `InsideArea` answers true, after `deploySkipped` posts the row's notice through `rowNotifier.send`:
the deploy of `<parent>` was skipped inside the area; way forward: deploy by hand from a host shell in a clone, outside the hub, of the repository the area file names, never from the prime.
An error from `InsideArea` is the step's Stuck reason, as a landing-config read error is.
The Land row otherwise runs as today.

`TestLand_DeployWaitsForThePush`, tier0, gains a row under 0.05 seconds: with `InsideArea` answering true, `RunDeploy` is never called, the row lands, and the notice carries the hand route.

**ImpactSummary:** One deps field with a nil default and one early branch in the deploy step; Land outside an area is unchanged.
