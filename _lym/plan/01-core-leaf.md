# Card 1 — core-leaf

**Create:**
- `internal/webstercore/doc.go`
- `internal/webstercore/wayforward.go`
- `internal/webstercore/wayforward_test.go`
- `internal/webstercore/leaf_enforcement_test.go`
- `internal/webstercore/testmain_test.go`
- `plan:internal/webstercore#WayForwardSteps` -> `func WayForwardSteps(steps ...string) string`
- `plan:internal/webstercore#TestWayForwardSteps` -> `func TestWayForwardSteps(t *testing.T)`
- `plan:internal/webstercore#TestLeafInvariant_StandardLibraryOnly` -> `func TestLeafInvariant_StandardLibraryOnly(t *testing.T)`

**Edit:**
- `internal/websterengine#wayForwardSteps`

**Extends:**
- `pattern/PATTERN-leaf-packages.md`
- `docs/overview.md`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/fabriccore/testmain_test.go`
- `internal/fabriccore/leaf_enforcement_test.go`
- `internal/testkit/scankit#AssertImportAllowlistNoStale`
- `internal/testkit/scankit#AssertNoImports`

**Intent:**
Create the leaf package `internal/webstercore` (D1, D10), the home of every webster rule the later cards move.

- `internal/webstercore/doc.go` opens the package doc: the core holds the rules `websterengine` and `webstercli` decide over what they read,
  as functions from plain facts in the core's own types, never `websterengine.State` or another reading package's type.
  Its outputs are a choice, a refusal with its way forward, or a path list the caller acts on.
  Where a choice turns on reads made one after another, the facts say which read is due next,
  so a verb reads no more than before and in the same order.
  It imports only the standard library, runs no git, starts no process, touches no filesystem and takes no lock.
  Each later card adds one paragraph naming its family.
- `WayForwardSteps` takes over the body of `internal/websterengine#wayForwardSteps` unchanged:
  `way forward: <a>` for one step, `way forward: 1) <a>; 2) <b>` for several, `""` for none.
  `wayForwardSteps` keeps its signature and returns `webstercore.WayForwardSteps(steps...)`, so no caller changes and every refusal keeps its words.
  Every core refusal of the later cards renders its way forward through it.
- `internal/webstercore/wayforward_test.go` holds `TestWayForwardSteps`, a tier0 table with rows for no step, one step and three steps,
  each expected string a literal.
  It holds the rule `internal/websterengine`'s `TestWayForwardSteps` in `findingtext_test.go` proves, which the engine's cut card deletes.
- `internal/webstercore/leaf_enforcement_test.go` holds `TestLeafInvariant_StandardLibraryOnly`, a tier0 scan as `internal/fabriccore/leaf_enforcement_test.go` holds:
  `scankit.AssertImportAllowlistNoStale` over `internal/webstercore` with no module import allowed,
  and `scankit.AssertNoImports` refusing `os`, `os/...`, `io/ioutil`, `io/fs`, `syscall`, `net` and `net/...`.
  It carries `//lym:guard` and `//lym:watch internal/webstercore/*.go internal/testkit/scankit/*.go`, as the fabriccore scan does.
  It is the one test of D1's closed import set; the acceptance criterion's review reads the same.
- `internal/webstercore/testmain_test.go` is an untagged support file that runs the package under `testmain.Main`, as `internal/fabriccore/testmain_test.go` does.
- `pattern/PATTERN-leaf-packages.md` gains a `## internal/webstercore` section after `## internal/loomcore`:
  it imports only the standard library and does no I/O: no `os`, `io/ioutil`, `io/fs`, `syscall` or `net` import, nor any under `os/` or `net/`;
  it holds the `lym webster` verbs' and the webster engine's decisions as functions from plain facts,
  and `websterengine` and `webstercli` read the run, hand the facts in and act on the result.
  The `PATTERN-leaf-packages` entry line in `PATTERN.md` does not change, and no PATTERN entry is added (D10).
- `docs/overview.md`'s package tree gains an `internal/webstercore/` line beside `internal/loomcore/`, worded as that line is.

The two new tier0 tests add under 0.2 seconds to one tier0 run.

**ImpactSummary:** One engine helper delegates to the new leaf package with its signature and words unchanged, so none of its many callers changes; two docs gain a section and a line.

**Commit:** 1: Add internal/webstercore, the leaf home of webster's rules
