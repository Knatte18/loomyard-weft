# Card 3 — rename-jacquard-files

**Rename:**
- `internal/loomengine/tapestry.yaml` -> `internal/loomengine/jacquard.yaml`
- `internal/loomengine/tapestry.go` -> `internal/loomengine/jacquard.go`
- `internal/loomengine/tapestry_test.go` -> `internal/loomengine/jacquard_test.go`

**Intent:**
Move the module's template to `internal/loomengine/jacquard.yaml` (D1) with its Go file and test file beside it, keeping git history.
The one surgical edit is the embed line in `jacquard.go`, `//go:embed tapestry.yaml` to `//go:embed jacquard.yaml`, so the package builds; every other change to these files is Card 4's.
No symbol is renamed: the hub sets no `language.rename_tools`, so the exported `Tapestry*` identifiers keep their names (overview, Shared Decisions).
