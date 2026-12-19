# Card 29 — beam-land-rules

**Create:**
- `internal/beamcli/landrules.go`
- `internal/beamcli/landrules_test.go`
- `plan:internal/beamcli#heldSlugFacts` -> `type heldSlugFacts struct`
- `plan:internal/beamcli#heldSlugsOf` -> `func heldSlugsOf(f heldSlugFacts) []string`
- `plan:internal/beamcli#parentTipFacts` -> `type parentTipFacts struct`
- `plan:internal/beamcli#parentUnmergedOf` -> `func parentUnmergedOf(f parentTipFacts) bool`
- `plan:internal/beamcli#pushBeamFacts` -> `type pushBeamFacts struct`
- `plan:internal/beamcli#pushBeamRefusal` -> `func pushBeamRefusal(f pushBeamFacts) error`
- `plan:internal/beamcli#TestLandRules` -> `func TestLandRules(t *testing.T)`

**Edit:**
- `internal/beamcli#hubLandDeps`

**Uses:**
- `internal/beamcli/doc.go`
- `internal/beamcli#errBeamHoldsLandings`
- `internal/beamcli#landDeps`

**After:**
- `27-beam-rig`

**Intent:**
Move the landing seams' held slugs, parent-unmerged and push-beam refusals (D2) out of `hubLandDeps`'s closures into pure functions in the new production file `internal/beamcli/landrules.go`.

- `heldSlugFacts` holds the prime's run ids and its task branch slugs; `heldSlugsOf` returns them as the `HeldSlugs` seam does today, run ids first.
- `parentTipFacts` holds, per parent tip read so far, whether the beam's head holds it; `parentUnmergedOf` reports whether any read tip is not held.
  The `ParentUnmerged` closure reads each tip's ancestry in order and stops at the first tip not held, as today, then asks the function.
- `pushBeamFacts` holds the beam's slug and the counts of its owed landing tips and its unsettled landings; `pushBeamRefusal` returns the `errBeamHoldsLandings` refusal, its way forward unchanged, when either is non-zero, and nil otherwise.
  The `PushBeam` closure keeps its reads and, on nil, its push, open and head read.
- `hubLandDeps` keeps its signature and every `landDeps` field it fills; the change is inside its closures only, so no deps field is assigned anew.

`TestLandRules`, in the new `tier0` file `internal/beamcli/landrules_test.go`, is one table per function with literal expectations: runs and branches in order; no tip, all held, one not held; no landing, an owed tip, an unsettled landing, both, with `errors.Is` against `errBeamHoldsLandings`.
The seams' only tests today are `deps_integration_test.go`'s `tier1` tests over a real hub, so the table is new (the overview's reading of D2), and card 32's landing deps flow keeps one wiring row of each seam.
The table adds under 0.1 seconds to one `tier0` run.

Bound: no moved function waits, sleeps, locks, spawns or assigns a deps field; `deps.go` is not ratchet-listed.

**ImpactSummary:** One production constructor of `internal/beamcli` has three closures call new pure functions, its signature and seams unchanged; no other package changes.
