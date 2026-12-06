---
round: 2
focus:
  - "Plan cards that add code to `internal/creelengine/verbs.go`, `internal/creelengine/fold.go`, `internal/beamcli/dobbydeps.go` or `internal/creelcli/cli.go`: check each file's line count in `cmd/lym/filelength_test.go`'s ratchet list against the card's growth, and whether the plan moves code out or names a destination file so `PATTERN-file-length` holds."
  - "The plan's run-post routing rule and its callers in `internal/orchroute` and `internal/creelcli`: for every geometry or record read the rule makes, such as `fabricengine.PrimeName`, `ReadOriginFor`, `hubgeom.ParentOf` and `hubgeom.DobbyGeometry`, settle whether a failure leaves a run's post going out, in the code those functions are defined in."
  - "The kind the plan gives the `Deps.Notice` seam in `internal/dobbyengine` and `internal/beamcli`: read every caller of that seam and settle whether the kind name and its stencil fit each line those callers send."
  - "The autonomy module's relay of an orch reply through `Store.ReplyWith` in `internal/creelengine/verbs.go`: settle which refusals creel makes for an original already settled, and whether the plan's drop conditions match them."
---

Focus targets the design-class and gating areas of the plan.
