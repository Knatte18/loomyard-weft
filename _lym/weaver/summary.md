# Plan: recipe-config-by-recipe

## Batches

- `01-yamlengine-area-moves`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configengine/layers.go`, `internal/yamlengine/move.go`
  - Pattern departures: none
- `04-jacquard-motif-modules`: done after 2 attempt(s)
  - Files changed outside its targets: `internal/configcli/configcli_test.go`, `internal/configreg/runsettings.go`, `internal/loomcli/hubfixture_helper_test.go`, `internal/loomcli/integration_parkedresume_test.go`, `internal/loomcli/parentseatwiring.go`, `internal/loomcli/smoke_driverstrand_test.go`, `internal/loomcli/smoke_helpers_test.go`, `internal/loomengine/config.go`, `internal/loomengine/config_test.go`, `internal/loomengine/jacquard.go`, `internal/loomengine/motif.go`, `internal/loomengine/review.go`, `internal/loomrecipe/blockrecipes_test.go`, `internal/shedadapters/burlerfix_test.go`
  - Pattern departures: none
- `05-jacquard-motif-prose`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `06-configreg-old-names`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configreg/runsettings.go`, `internal/hubreconcile/ensure_crossmodule_integration_test.go`, `internal/hubreconcile/walk.go`
  - Pattern departures: none
- `07-configsync-cross-pass`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configsync/configsync_test.go`, `internal/configsync/crossmove.go`
  - Pattern departures: none
- `08-configcli-old-names`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configcli/configcli.go`
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand (test)
    cmd/lym/clitree_test.go:413: lym config: Long is 2002 bytes; the cap is 2000, so move the long page into the package doc
- github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_MovesKeysAcrossModules (test)
    internal/hubreconcile/ensure_crossmodule_integration_test.go:158: light.jacquard holds a motif module; want the derived block to leave the discussion settings out
Full log: /home/knatte/Code/loomyard-LYMHUB/motif-jacquard-config/.lym/verify/verify-9.log
Cards whose commits touched a failing package: 06-configreg-old-names
```

- `55b0e0f65315de9915236afd130bfa67237747c9` fix: trim the config Long text under its cap and give the cross-module profile fixture a jacquard block with no discussion settings
