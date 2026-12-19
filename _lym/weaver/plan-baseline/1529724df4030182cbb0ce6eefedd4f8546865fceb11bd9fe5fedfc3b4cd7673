# Card 31 — beam-deps-flow

**Create:**
- `plan:internal/beamcli#TestHubLandDeps_Flow` -> `func TestHubLandDeps_Flow(t *testing.T)`

**Delete:**
- `internal/beamcli#TestHubLandDeps_PushBeamRefusesWhileTheBeamHoldsLandings`
- `internal/beamcli#TestHubLandDeps_ReadyReads`
- `internal/beamcli#TestHubLandDeps_HeldSlugs`
- `internal/beamcli#TestHubLandDeps_ParentUnmergedReadsTheUpstreamTip`
- `internal/beamcli#TestHubLandDeps_DraftThenRecordStampsAndCommits`
- `internal/beamcli#TestHubDobbyDeps_LandingSeamsOverOneRig`

**Uses:**
- `internal/beamcli#hubLandDeps`
- `internal/beamcli#hubLandSeams`
- `internal/beamcli#landingHub`

**After:**
- `26-beam-rig`
- `28-beam-land-rules`

**Intent:**
Add `internal/beamcli`'s `tier1` landing deps flow (D4), folding `deps_integration_test.go` and the landing-seam test of `dobbydeps_integration_test.go`.

`TestHubLandDeps_Flow` goes in `internal/beamcli/deps_integration_test.go`, over one hub from the rig's `landingHub`, its steps in order:
the land deps read the beam's readiness and its held slugs, a parent unmerged until its upstream tip lands, a push refused while the beam holds a landing and taken once it settles, and a description drafted then recorded, stamped and committed;
the dobby's landing seams over the same hub land only a flagged beam, mark ready by committing an uncommitted flagged record, release a filed task and read the code-review caps from the hub's config, read a beam's landing record as its pull request, and read a run's land notice from its worktree's layer.
Each step asserts the seam's answer and the records the hub then holds, and keeps one wiring row of each function card 28 moved.
Its steps are the cases of the six deleted tests.
The flow stays `tier1`, the lowest tier a real hub runs in.

**ImpactSummary:** Test-only inside `internal/beamcli`'s `tier1` files: six tests fold into one flow; no production file or other package changes.
