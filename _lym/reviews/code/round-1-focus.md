---
round: 1
focus:
  - "internal/battencli/dobbyreads.go `HubSlots` and `parkedHoldsNoSlot`: settle whether a parked run with no pending dependency and no held lock is judged from outside its dobby the way `beam.max_runs` judges it, and whether a failed read counts the run (never frees a slot wrongly)."
  - "internal/dobbyengine/parked.go `resumeParkedRuns`: settle whether the hub read, the `hubCapHolds` check and the break order take a slot under both caps, wait when either is full, and share the `hubRead` episode with the start step without a stale or double-counted `running`."
  - "internal/tendercli/runintents.go `resumeVerdict`: settle whether setting `Park` aside on `PauseCovers` or a batten pause intent lifts the pause and leaves the run parked, and still refuses a parked run no pause holds."
  - "internal/loomcli/gotoresume.go `clearParkMarkAfterGoto`: settle whether `state.ErrDecode` catches the undecodable plan-ahead record, whether the way forward names a path and repair that work, and whether the corrupt-record row of `TestParkedGoto_OverRealHub` asserts it."
  - "Tests added or changed in hubslots_integration_test.go, parked_test.go, runintents_test.go and aheadawait_integration_test.go: settle whether each guards a break that lands wrong code or corrupts run state, against the test-economy rule, and whether any existing assertion was loosened."
  - "Commit trailers: settle whether each `Root-Cause:` names the defect its diff removes."
---

The decision record holds the board entry alone, with three gaps: the plan-ahead decode failure's way forward, the hub slot of a parked run, and the resume of a paused parked run.
Each focus entry maps to one gap, plus the tests and trailers.
