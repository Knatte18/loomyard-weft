---
round: 2
focus:
  - "internal/gatecli: runTest sets request.goNotices from cfg.GoExtras() in run.go. Settle whether a test that drives runTest on a Go hub fails when that assignment is removed, and whether its expected started lines match what gateslot.ParseStartedLines reads for the tiers it runs."
  - "internal/claudecli/machine.go: operatorLaunchInTenter refuses on any failed shuttle config load, including when the hub's default layer leaves shuttle.tenting off. Settle whether a ruling in the decision record or the board entry covers that case, and whether the code and internal/claudecli/doc.go agree with it."
  - "internal/hardenshed/live.go (the LiveDeps.Run doc) and internal/loomcli/hardenwiring.go (hardenLiveRun and its doc): settle whether both state when Refused is set, on a Go hub and on a hub of another language, as the code behaves."
---
