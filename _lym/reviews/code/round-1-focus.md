---
round: 1
focus:
  - "docs/dotnet-hub.md, 'A complexity limit in the build': check each claim against Microsoft's documentation, as the decision record asks: off by default and not turned on by AnalysisMode All, the CodeMetricsConfig.txt syntax and its AdditionalFiles wiring, the default threshold of 25, 'greater than' as the breaking condition, and the EnableNETAnalyzers note for older targets."
  - "docs/dotnet-hub.md, same section: can an owner follow it from start to end, including how to find the highest value already in the repository and where the three files sit when the solution is not at the repository's root?"
  - "docs/dotnet-hub.md, 'Where the gates run': check each statement about beam.gate_host against the code that places gate runs and against '## Tiers' and the rest of the page: what 'auto' does, what happens to a run that cannot go to the farm (including a call pinned to the farm), where the Finalize gate runs under each value, and the lym config command shown."
  - "Figures and recorded decisions: do the trial numbers quoted in docs/dotnet-hub.md match what docs/research/csharp-farm-trial.md measured, for the same cases, and do the status and outcome of both research reports and their docs/research/README.md lines say what the decision record lists and agree with each other?"
  - "internal/lenses/sets/csharp.yaml, numerics lens: does the new wording ask for what the decision record asks, with judgement left to the reviewer, and does it hold up against the repository's wording criteria?"
---

The diff is prose and lens wording with no lym code change, so the weight of round 1 is on the accuracy of claims.
