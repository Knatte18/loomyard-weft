---
round: 4
focus:
  - "In `_lym/discussion/decision-record.md`, check how the fact that a uv-managed CPython (and a `.venv` made from it) runs after being copied to another directory is settled: D6 sends the install to the farm, which runs it from the farm's toolchain directory, D5's kept build runs a `.venv` from another directory, and `## Open risks` has held the fact as unobserved. Settle whether it is now recorded with its evidence in Constraints, or what the parent decided about the gap."
  - "If the record accepts that fact as unobserved, check that D6's Bound states what a failure costs, and that the stated cost matches how the gate judges a failing build command on the farm (`internal/gatecli/farmattempt.go:547-562` maps a refusal, low free space and a missing result to no verdict; how a failing build exit is judged needs reading). Check that the tier1 farm acceptance row that observes the fact on the farm is still there."
---
