# Seed the halted run's autonomy through configengine in viewcli's test

`viewcli-halt-seed-config-set` · Task · bug, config

Depends on: [`hub-view-now`](design-hub-view-now.md), [`hub-view-runs`](design-hub-view-runs.md), [`hub-view-board-cost`](design-hub-view-board-cost.md), [`hub-view-now-followup-802cd0`](design-hub-view-now-followup-802cd0.md)

`seedHaltedRun` in internal/viewcli/hubs_test.go writes the beam module's config with `hubforge.SeedBoltConfig` and the literal text `autonomy: halts`.
PATTERN-test-stand-ins writes another module's config only through `configengine.Set` over that module's template.

Idea: replace the call with `configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, ...)` with `dobbyengine.AutonomyKey` set to the halts level from its named constant, as internal/beamcli/dobbydeps_integration_test.go does.
Commit the Bolt checkout afterwards if `TestListHubs` then no longer shows the halt.

Seen as finding F15 of hub-view-now's Code-Bouncer round 2, accepted at the hard cap.