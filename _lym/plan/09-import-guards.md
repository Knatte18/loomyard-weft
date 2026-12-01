# Card 9 — import-guards

**Create:**
- `plan:internal/testkit/scankit#ImportGraph` -> `func ImportGraph(t testing.TB) map[string][]string`
- `plan:internal/testkit/scankit#TestFileImports` -> `func TestFileImports(t testing.TB, pkgDir string) map[string][]string`
- `plan:internal/testkit/scankit#Closure` -> `func Closure(graph map[string][]string, roots ...string) map[string]bool`
- `plan:internal/testkit/scankit#TestClosure` -> `func TestClosure(t *testing.T)`
- `plan:internal/fabriccore#aboveFabric` -> `func aboveFabric(graph map[string][]string, fabric, cut []string) map[string]bool`
- `plan:internal/fabriccore#barredTestImports` -> `func barredTestImports(graph map[string][]string, imports map[string][]string, above map[string]bool) []string`
- `plan:internal/fabriccore#importPath` -> `func importPath(graph map[string][]string, from, to string) []string`
- `plan:internal/fabriccore#TestAboveFabric` -> `func TestAboveFabric(t *testing.T)`
- `plan:internal/fabriccore#TestFabricTests_ImportNothingAboveFabric` -> `func TestFabricTests_ImportNothingAboveFabric(t *testing.T)`
- `plan:internal/fabriccore#TestFabricProduction_ImportsNothingAboveFabric` -> `func TestFabricProduction_ImportsNothingAboveFabric(t *testing.T)`

**Uses:**
- `internal/testkit/scankit#Walk`
- `internal/testkit/scankit#ModuleRoot`
- `internal/testkit/scankit#RequireFloor`
- `internal/testkit/tiergate#Require`
- `internal/fabriccore/doc.go`

**Intent:**
Two tier0 guards close D12 and D13 for the three fabric packages, `internal/fabricengine`, `internal/fabriccore` and `internal/fabriclayout`.
They read source files only, spawn nothing (no `go list`), and live in a new test file of `internal/fabriccore`'s internal package `fabriccore`, beside its leaf enforcement tests, with their helpers in the same file, since only tests call them (`PATTERN-test-only-code`).
Both guards carry `//lym:guard` and no `//lym:watch`, since each scans the module's Go code under `internal/` and `cmd/` and any file there can change its outcome (`PATTERN-test-speed`).

`internal/testkit/scankit` gains three helpers in `scankit.go`, standard library only like the rest of the kit, and its package comment names them:
`ImportGraph` parses every non-test `.go` file under `internal/` and `cmd/` with `parser.ImportsOnly`, skipping the kit's skip set, and maps each package directory, module-relative with slashes, to its in-module imports in the same form (the module path read from `go.mod` and trimmed);
build constraints are not evaluated, so a package's imports are the union over its files, which can only widen a closure.
`TestFileImports` maps each `_test.go` file of one package directory to its in-module imports.
`Closure` returns the roots and every package the graph reaches from them.
`TestClosure` is a tier0 table over a made-up graph: a chain, a cycle, a root with no edges and an import missing from the graph.

The guards share one definition of "above fabric", D12's, in `aboveFabric`:
a package is above fabric when it is one of the cut modules `internal/shedengine`, `internal/shedrun`, `internal/stencilstore` and `internal/vscode`, or when it lies outside the three fabric packages and its closure holds `internal/fabricengine` or a cut module.
`barredTestImports` names each import of a test file that is above fabric, other than `internal/hubforge` and the kits under `internal/testkit` none of whose imports is above fabric save `internal/hubforge`;
so `internal/testkit/boardkit`, `internal/testkit/envkit` and `internal/testkit/takeoverkit` are barred.
`importPath` names the chain of imports from one package to another, for the production guard's message.
`TestAboveFabric` is a tier0 table over a made-up graph that drives the failure branches the real tree no longer reaches:
a cut module is above; a package importing the engine is above; a package reaching a cut module through another is above; a fabric package and a package below fabric are not;
a test file importing `internal/hubforge` is admitted, one importing a kit whose only above import is `internal/hubforge` is admitted, and one importing a kit that imports a board package above fabric is barred;
and an engine importing a package that imports a cut module gives the path from the engine to that module.
- `TestFabricTests_ImportNothingAboveFabric` fails for each test file of the three packages with a barred import, naming the file, the import and the way forward: rewrite the test over fabric's own options, snapshot or git state, or move it to the package of the module it pins.
- `TestFabricProduction_ImportsNothingAboveFabric` fails when the closure of the three packages' production imports holds a package above fabric other than the three themselves, naming the package and the import path that reaches it.
  Go refuses an import cycle, so a package in the engine's own production closure cannot import the engine; this guard can fail only on a cut module or a package that imports one, and its message says which.
Each guard also fails, through `scankit.RequireFloor`, when its scan finds no test file or no production import, so a broken walk cannot pass vacuously.
Card 7 lands first, so both guards pass on this tree; `TestAboveFabric` holds that each would fail on the inputs above.

The two guards parse the module's import blocks once each and add about 4 seconds to one `tier0` run, and `TestClosure` and `TestAboveFabric` about 0.02 seconds.
`internal/fabricengine`, `internal/fabriccore` and `internal/fabriclayout` change no production code here.

**Commit:** 9: fabric: guard fabric's test and production imports against modules above it
