# Card 17 — nested-modules-in-impactset

**Create:**
- `plan:internal/impactset#NestedModules` -> `func NestedModules(moduleDir string) ([]string, error)`
- `plan:internal/impactset#moduleGraph.moduleTargets` -> `func (g moduleGraph) moduleTargets(importPaths map[string]bool) []ModuleTargets`
- `plan:internal/impactset_test#TestNestedModules` -> `func TestNestedModules(t *testing.T)`

**Edit:**
- `internal/impactset#listPackages` -> `func listPackages(ctx context.Context, worktree, module string) ([]pkg, error)`
- `internal/impactset#DependentPackages`
- `internal/impactset#deriveTargetSet`
- `internal/impactset#impactedFor`
- `internal/impactset#pkg`
- `internal/impactset#moduleGraph`
- `internal/impactset#newModuleGraph`
- `internal/impactset#targetsFor`
- `internal/impactset#Targets`
- `internal/impactset/doc.go`
- `internal/impactset#TestTargetsFor`
- `internal/impactset#TestDerive_OverARepository`

**Intent:** Let a derivation place a changed file of a nested module, and follow imports across the module boundary.

`NestedModules` reads the `go.mod` of a module directory and returns the directories its `replace` lines point at
that lie inside it and hold a `go.mod`, as sorted slash paths relative to it.
A directory with no `go.mod` of its own has none, and a file that does not parse is an error.
A nested module the root does not replace with a local path stays outside every run, as now:
the root build does not use it, so a hub with such a module keeps its behavior.

`listPackages` lists one module of the worktree, `.` for the root, with every directory relative to the worktree.
`deriveTargetSet` joins the packages of the root module and each nested one into one graph,
so a changed `lymnet` package brings in the lym packages that import it, and the reverse reach holds too.
`pkg` records its module's directory, empty for the root module, which hand-built graphs leave unset.
`moduleTargets` turns a set of packages into one `ModuleTargets` per module, the root first and the rest by directory,
each with package arguments relative to its own module.
A change of the `go.mod` or `go.sum` of any module of the graph falls back to whole, naming the file.
A nested module that cannot be listed falls back as the root does.
So does a root `go.mod` that does not parse: `deriveTargetSet` calls `NestedModules` before it lists any module,
and turns its error into a whole fallback naming the cause,
never into an error, whose refusal would tell the caller to re-run a command that cannot succeed.

`//lym:guard` tests are looked for in the root module alone, since the guard step runs there.
The package doc says so: a guard over the module's files lives in lym, and a nested module's own scan runs with its package.
It also says that `DependentPackages`, which a card's scope widens with, stays inside one module.

Tests:

- `TestNestedModules`, `tier0`, covers a replaced directory, one outside the module, one holding no `go.mod`,
  a nested module with no replace line, and a directory with no `go.mod`.
- `TestTargetsFor`, `tier0`, gains rows over the test graph with a nested module whose package a root package imports:
  a change to the nested package gives both modules their targets, a change to the root importer gives the root alone,
  and a nested `go.sum` change falls back.
- `TestDerive_OverARepository`, `tier1`, keeps its step for a nested module the root does not replace, which still falls back,
  and gains one where it does and the nested file's change derives that module's package.
  The new step commits the nested module and its replace line first and takes that commit as its base,
  since a `go.mod` change inside the diff falls back before the nested file is judged.

The `tier0` rows add under 1 second to one `tier0` run.

**ImpactSummary:** Derivations over a repository whose root go.mod replaces no path inside it are unchanged; gatecli's callers take the extra module entry through the per-module form they already run.
