# Build hubgeom's test pairs once in a shared hub template

`docs/benchmarks/test-package-cost-ranking.md` lists `internal/hubgeom` among the Go test packages that start the most processes and git calls.
Hub tests added pairs to their own hub copies, each pair add starting further processes and git calls.
The package now declares one registered hub template, `geometryHub`, built once per test binary.
It holds two task pairs forked from the prime, and a beam with three task pairs forked from it, every pair pushed.
Each hub test copies the template.
A pair's role comes from the template's fork parents and beam mark, or from board and origin records the test writes in its copy.
Only test files change.

| `internal/hubgeom` | Before | After |
|---|---|---|
| Processes | 541 | 285 |
| Git calls | 540 | 284 |
| Top-level test functions | 34 | 30 |

Before is the package's cost baseline for the test run that covers its unit and integration tests together.
After is one run of the same tests on the branch, on a remote host: 141 tests passed.
Later commits change only a test comment and a failure message.
The test function counts are the `func Test` declarations in the package, `TestMain` excluded.

## What a reviewer should know

- `internal/hubgeom/hubtemplate_integration_test.go` declares the template and its pair slugs.
- `TestBeamModes` takes the four former BeamModes tests as ordered steps over one copy.
  The steps share the copy, so a file an earlier step set stays in place until a later step rewrites it.
  The failed-read step runs last, since it breaks the beam's landing record that the first step updates.
- `TestTaskSettingChain` takes the former `TestTaskSettingChain_Errors` cases as steps after its parallel chain cases.
  Those cases run inside one group so they finish first.
- `TestGeometryOverRealHub` now checks the webster and reed parent names from the origin record in one step on one pair.
  That step restores the origin record it rewrites, since the lock-directory step later resolves the same pair's parent.
  The button step overwrites the other task pair's origin record,
  and the recreated-sibling step then rebuilds that pair's records worktree.
- `TestParentOf` rewrites the origin records of two of the beam's task pairs and of the beam itself,
  for the rows for a removed parent, no parent worktree and the prime's branch under another name.
  Each rewrite replaces whatever parent the pair was forked from.
- `TestEngineWorktree` uses the template's beam as the one marked through its origin record,
  and a task pair the board flags as a beam as the one known only by the board.
- `TestSetAutonomy_WritesTheLevelOfTheBeamItRunsIn` copies the template before it installs the Bolt replay seam,
  so a template build that its copy starts runs without that seam.
- Pairs the old tests added without a push are now pushed in the template.

## Merge danger

**Door:** two-way
**Blast radius:** tests
