---
round: 2
focus:
  - "internal/dobbyengine/hubdefaults.go, MoveHubDefaultsToPrime: does each per-task value moved from the hub's default beam.yaml into the prime's resolve as the lookup would have answered it? Settle quoted strings such as autonomy \"true\", non-bool scalars, empty strings, values the lookup refuses, and values holding an envsource marker, whose .env directory may differ between board and prime."
  - "internal/hubreconcile/beamdefaults.go, moveBeamDefaultsToPrime: what does the move commit and push when the prime's beam.yaml has staged or unstaged edits, and what is left in both files after a mid-merge prime, a failed prime commit, or a failed hub-wide commit followed by a next walk?"
  - "internal/dobbyengine/hubdefaults.go, HubDefaultSetting.MoveLine: is each mailed line true for what happened, including on a walk that follows one whose board commit failed?"
  - "The prime commit and the board drop are pushed separately: what does a machine resolve when it has the board drop but its prime has not pulled the move commit, and does the Merge danger section of _lym/landing/summary.md match that?"
  - "internal/configcli/hubwide.go, setHubWide and refuseDefaultDenied: do --layer default --set and an editor save treat a per-task key as the board entry asks, including a set to the value the file already holds, and does the doc comment describe the behaviour?"
  - "Tests in internal/hubreconcile, internal/configcli and internal/dobbyengine: which behaviours the diff adds have no test, among the move's skip and recovery paths, the default-layer pass branches, and a beam.yaml that does not parse?"
  - "pattern/PATTERN-config-layers.md: do the Rule line on meaning changes and the per-task section agree about the walk step that moves per-task beam settings?"
---
