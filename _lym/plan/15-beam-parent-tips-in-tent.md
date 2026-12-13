# Card 15 — beam-parent-tips-in-tent

**Edit:**
- `internal/beamcli#hubLandDeps`

**Uses:**
- `internal/tenting#InsideEnv`
- `internal/beamcli/doc.go`

**Intent:**
D10: the orch's `lym beam ready` and `lym beam merge-parent` fetch the beam's parent branch through `ReadParentTips(parentBranch, true)` in `hubLandDeps`'s `beamParentTips` closure (`internal/beamcli/deps.go`), before any tent check, and a fetch writes the code store.
Inside a tent (`tenting.Inside()`) that second read takes no fetch and judges on the tracking refs as they stand, as it does today when the hub's push skip is set: the condition that gates the fetching read gains `!tenting.Inside()`.
Its comment states that a tented `ready` or `merge-parent` judges on tracking refs as old as the last fetch outside the tent (D10's Bound).
The branch is a one-condition skip that loses no data, so no test is planned for it.
`hubLandDeps`'s two other `ReadParentTips` calls pass `false` already, and the callers in `internal/loomcli` and `internal/landingshed` run in a run's Finalize and landing, which run outside every tent, so D10's search left them untouched.

**ImpactSummary:** One condition in one closure; outside a tent the read fetches as today.

**Commit:** 15: Read a beam's parent tips without a fetch inside a tent
