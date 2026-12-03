```yaml
lens: code-affected-set
outcome: reported
```

Task: list what the diff's changes force outside the lines they touch, and flag every member left wrong (lens code-affected-set).

**Per change, the set found, covered or not:**
- **`desktop.tiling` keys retired** (`internal/desktophook/config.go`, `template.yaml`):
  - `desktophook/config_test.go` and the configengine `RetiredKeys` and `HasMachineLayer` path are covered.
  - `configreg/configreg_test.go:295` is not covered. It still expects the desktop module's machine keys to include `tiling.min_tile_height` and `tiling.min_tile_width`.
  - `reedcli/placewindowchild_integration_test.go` (setMachineDesktop) and `reedcli/retile.go` are covered.
- **Wording moved from grids to tiles** (doc comments of the openers and the hook):
  - `kwinplace/doc.go`, `reedcli/doc.go`, `reedcli/placewindowchild.go`, `reedcli/watchwindowchild.go`, `reedcli/retile.go` help, `docs/overview.md` and `template.yaml` are covered.
  - Not covered:
    - `reedcli/window.go:5`
    - `machinecli/doc.go:36`
    - `desktophook/window.go:9` (the package doc of a module the diff changes)
- **New hidden `arm-window` verb** (`ArmVerbName`, `ArmedField`, `--armed` flag on place-window):
  - The `reedcli/cli.go` pre-run skip list and header, `reedcli/doc.go`, both openers (`reedcli/window.go`, `machinecli/start.go`), `machinecli/cli.go` deps, `kwinplace.Spawn` and its callers are covered.
  - Integration tests (`start_integration_test.go`, `placewindowchild_integration_test.go`, `handterminalwindow_integration_test.go`) are covered.
  - No doc lists the hidden reed verbs elsewhere.
- **watch-window `--desktop` flag and `WindowWatch.Desktop` removed:**
  - `watchwindowchild.go`, `placewindowchild.go` and `placewindowchild_integration_test.go` argv are covered.
  - A repo-wide grep finds no other reference.
- **Retile envelope `overflowed` renamed to `seated`:**
  - `reedcli/retile.go` fields, Long help and error-envelope count are covered, and so is `kwinplace/retile_test.go`.
  - No other reader in the repo.
- **Signature changes:**
  - `OpenWindow` now returns `OpenedWindow` and takes an arm callback.
  - `Spawn` gained `armed`.
  - `WhenPlaced()` lost its desktop argument.
  - `Request` and `RetileRequest` lost `OtherBoltDirs` and the min-tile fields.
  - All callers and tests found by grep are updated: machinecli, reedcli, kdekit-based opener, flow and retile tests.
- **Removed symbols:**
  - `CreateDesktops`, `desktops.js`, `NewDesktop`, `Capacity`, `GridFor`, spill, `otherHubBoltDirs` and `Regrid`/`RegridAfterClose`.
  - A grep finds no remaining reference.
- **Rules:**
  - No `Pattern-Departure:` trailers are in the range.
  - No declared PATTERN changes.
  - The retired key follows `pattern/PATTERN-config-layers.md` ("A key a module retired is such a key like any other: the load warns of it and no loader reads it"), so it is covered.
  - The new verb sits in reed's cobra subtree, so `PATTERN-cli-cobra` is covered.

**Findings:**

1. **BLOCKING** — consistency — `internal/configreg/configreg_test.go:295`
   - The desktop module's expected machine keys still list `tiling.min_tile_height` and `tiling.min_tile_width`.
   - `configengine.MachineKeys` derives them only from `ConfigSpec().Categories` (`internal/configengine/layers.go:220`).
   - The diff removed those categories from `internal/desktophook/config.go`, so this assertion now fails.
   - Fix: drop the two keys from `wantMachineKeys` for `desktop`.
   - If the verify gate ran this package, the gate already decides this. Downgrade or reject it then.

2. **LOW** — consistency — three doc comments still say "a window it did not move into a desktop's grid":
   - `internal/reedcli/window.go:5`, a file the diff edits; its header line 4 changed but line 5 was left.
   - `internal/machinecli/doc.go:36`
   - `internal/desktophook/window.go:9`, the package doc of a module whose config the diff changes.
   - The focus asks that the package docs leave nothing about grids.
   - Fix: say "a window it did not move" in each, as `placewindowchild.go` and `template.yaml` now do.

Tool calls:
1. Repo-wide grep for removed symbols, keys and grid wording: the manifest held only the changed files, not the rest of the repo.
2. Read `configreg_test.go:280-305` and the configengine `MachineKeys`/`HasMachineLayer`/retired-key code: needed to tell whether the stale key list in the test still holds.
3. Grep for the reed window verb names across code, docs and tests: needed to find callers and docs outside the diff.

No throwaway repositories created.
