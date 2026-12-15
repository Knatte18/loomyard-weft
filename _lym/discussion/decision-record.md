## Goal

```markdown
`seedHaltedRun` in internal/viewcli/hubs_test.go writes the beam module's config with `hubforge.SeedBoltConfig` and the literal text `autonomy: halts`.
PATTERN-test-stand-ins writes another module's config only through `configengine.Set` over that module's template.

Idea: replace the call with `configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, ...)` with `dobbyengine.AutonomyKey` set to the halts level from its named constant, as internal/beamcli/dobbydeps_integration_test.go does.
Commit the Bolt checkout afterwards if `TestListHubs` then no longer shows the halt.

Seen as finding F15 of hub-view-now's Code-Bouncer round 2, accepted at the hard cap.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Overtaken: close with no change

Decision: The change is already on main (28dabdb57, 87eb95633): seedHaltedRun sets the autonomy through configengine.Set. The task is overtaken; write the stop report as its description and close it with no code change.

Rationale: The asker and the answerer both confirmed no SeedBoltConfig call or literal remains in internal/viewcli.

### Added after Discussion (parent, 2026-12-15): No bug fixed: the change already landed on main

Decision: The run makes no change, so it adds no test; the red-first gate passes on this record.

Rationale: 28dabdb57 and 87eb95633 already made the change; nothing fails on the merge base.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
