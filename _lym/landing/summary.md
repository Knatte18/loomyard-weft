# Build hubgeom's test pairs once in a shared hub template

`docs/benchmarks/test-package-cost-ranking.md` lists `internal/hubgeom` among the Go test packages that start the most processes and git calls.
Most of that cost came from pairs: each hub test added its own pairs to its own hub copy, 29 pair adds over 12 copies.
The package now declares one registered hub template, `geometryHub`, built once per test binary.
It holds two task pairs forked from the prime, and a beam with three task pairs forked from it, every pair pushed.
Each hub test copies the template and gives each pair its role through the board and origin records it writes in its copy.
Only test files change.

| `internal/hubgeom` | Before | After |
|---|---|---|
| Processes | 541 | 285 |
| Git calls | 540 | 284 |
| Top-level test functions | 34 | 30 |

Before is the package's cost baseline for the test run that covers its unit and integration tests together.
After is one run of the same tests on the branch tip, on the same remote host: 141 tests passed.
The test function counts are the `func Test` declarations in the package, `TestMain` excluded.

## What a reviewer should know

- `internal/hubgeom/hubtemplate_integration_test.go` declares the template and its pair slugs.
- `TestBeamModes` takes the four BeamModes tests as ordered steps over one copy.
  Each step writes every source it asserts on.
  The failed-read step runs last, since it breaks the beam's landing record that the first step updates.
- `TestTaskSettingChain` takes the former `TestTaskSettingChain_Errors` cases as steps after its parallel chain cases, which run inside one group so they finish first.
- `TestGeometryOverRealHub` now checks the webster and reed parent names from the origin record in one step on one pair.
  That step restores the origin record it rewrites, since the lock-directory step later resolves the same pair's parent.
  The button step overwrites the other task pair's origin record, and the recreated-sibling step then rebuilds that pair's records worktree.
- `TestParentOf` keeps its parallel rows on distinct pairs.
  The rows for a removed parent, no parent worktree and the prime's branch under another name rewrite the origin records of the beam's task pairs and of the beam itself.
  The rewrite replaces whatever parent each pair was forked from, so the rows read the same as before.
- `TestEngineWorktree` reads the template's beam as the beam marked through its origin record, and a task pair the board flags as a beam as the beam known only by the board.
- `TestSetAutonomy_WritesTheLevelOfTheBeamItRunsIn` copies the template before it installs the Bolt replay seam, so a template build its copy starts runs without that seam.
- The pairs the old tests added without a push are now pushed in the template, and every case passes with them pushed.

## Merge danger

**Door:** two-way
**Blast radius:** tests
