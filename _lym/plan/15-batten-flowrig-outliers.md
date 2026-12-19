# Card 15 — batten-flowrig-outliers

**Create:**
- `plan:internal/battencli#bareHub` -> `var bareHub hubforge.Registration`

**Move:**
- `internal/battencli#seedBeamFlowBoard`
- `internal/battencli#dobbyFlowWriteRun`
- `internal/battencli#dobbyFlowPair`
- `internal/battencli#dobbyFlowWriteHandOverMark`
- `internal/battencli#dobbyFlowForgetRunAtCleanup`
- `internal/battencli#dobbyFlowSetPark`
- `internal/battencli#dobbyFlowParkAtCleanup`

**Edit:**
- `internal/battencli#TestBattenRun_RefusesWhatItMustThenCreatesSeedsRunsLandsAndTearsDownATask`
- `internal/battencli#TestPassNetworkGate`
- `internal/battencli#TestLandDeps_PullWithAnOwedLandingPush`
- `internal/battencli#TestReviewTask_PairStandsWhileOriginHoldsTheBranch`

**Uses:**
- `internal/battencli#copyRegistered`
- `internal/battencli#copyHub`

**Intent:**
Make `internal/battencli/flowrig_integration_test.go` the one `tier1` rig and take the outliers into it (D2).

- `bareHub`, in the flow rig, is the registered template of the bare prime-anchored shape (`hubforge.Shape{Anchor: "."}`, no pairs), keyed `battencli-bare`.
  The createflow, passgate, landpull and review teardown tests, which today build that shape with `copyHub(t, hubforge.Shape{Anchor: "."})`, copy `bareHub` through `copyRegistered`, so they share one template as the other flows do.
- `seedBeamFlowBoard`, beamflow's local board seeding, and dobbyflow's own helpers move unchanged into the flow rig.
  dobbyflow's step functions (`dobbyFlowReadsRunRows` and the others) stay in their file, since they are the flow's steps, not support.

`copyHub` keeps its other callers, if any remain after this card; a `copyHub` no test calls is deleted by the package's cut card.
No test changes what it asserts, and the `tier1` copies of a hub do not change in number; the D10 count reads `copyRegistered` and `copyHub` alike.

**ImpactSummary:** test-only, `tier1`: four flow tests copy a registered template in place of a bare shape, and seven helpers move into the flow rig with their callers unchanged.
