```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: tracing the code that already runs and reads or depends on what D2–D8 change, and checking whether each decision's result survives it.

**Findings**

1. **MEDIUM** (D5, Scope Out): the cut can break the tree-sitter link guard, and the record says nothing about it.
   - `cmd/lym/treesitterlink_integration_test.go`'s `treeSitterAllowedLinks` lists `internal/loomshed` for the reason "its gate tests assert resolve-backed findings through planglyph.NewSlottedIndex".
   - `PATTERN-test-speed` says the guard fails when a listed package's test binary no longer links tree-sitter.
   - In loomshed, only `aheadscope_test.go`, `citations_integration_test.go`, `gatefindings_test.go`, `partcheck_test.go`, `gates_test.go` and `dependencyawait_test.go` call `NewSlottedIndex`. D5 deletes "the plan, parts and raddle parsers' findings" re-checks, and those are the gate, partcheck and aheadscope tests. If every caller goes, or the kept flows build their index without planglyph, the guard fails.
   - `cmd/lym` is outside Scope, so the run cannot fix the list.
   - Fix: keep at least one kept flow on `NewSlottedIndex`, or put the list entry's removal in scope.

2. **LOW** (D2, loomshed red-first and verify-gate rule moves): moved code can escape a narrowed gate's guard.
   - `cmd/lym/verifiedtree_test.go` watches `internal/loomshed/verifygate.go` and `internal/loomshed/redfirstgate.go` by exact file name through its `//lym:watch` patterns.
   - D2 puts each moved rule in a new file. If the moved code holds anything that guard scans for, the new file falls outside its patterns, so a narrowed gate skips it. Only a whole gate catches it.
   - A pure decision with no verify call survives this. The record should state the bound: the moved function holds no verify-tree or gate call.

3. **LOW** (D5, past-finding deletes): an ordering guard named in a comment could be deleted.
   - The header of `internal/loomshed/planwrite_test.go` names `internal/shedadapters/multillm_test.go` as the home of an ordering guard.
   - D4 folds the MultiLLM producer tests into one table, and D5 deletes past-finding tests.
   - If the fold drops that ordering guard, D8 only updates the comment, and the ordering defect is lost. D5's "unless broke before" clause covers it only if the plan writer finds the comment.
   - Fix: name that guard among D5's kept cases, or as a row the MultiLLM table must hold.

**Paths traced, survives or breaks**

- D2 versus `cmd/lym/daemonwakeups_test.go`, which lists `internal/sheddriver/drive.go`, `internal/shedverbs/loopwait.go`, `loop.go`, `status.go` and `loopwatchdog.go` as wait sites: survives, since a pure decision holds no wait.
- D2 versus `cmd/lym/filelength_test.go`'s ratchet: survives, since D2 lowers the entries.
- D2 versus `cmd/lym/verifiedtree_test.go`'s watch patterns: survives if the moved code holds no guarded call (finding 2).
- D2 versus `cmd/lym/configstrictness_test.go`'s `internal/sheddriver` entry: survives, since no config key changes.
- D3 versus `internal/testkit/shedfake/` used by other packages: survives, since the kit is unedited.
- D5 versus `treeSitterAllowedLinks`: may break (finding 1).
- D5 keeps versus `internal/loomrecipe/coverage_guard_test.go`'s comment on the shedrecipe coverage guard, and `internal/mergeresolve/seam_enforcement_test.go`'s and `internal/shedbuild/seam_enforcement_test.go`'s comments on the seam tests: survives, since all are kept.
- D5 versus `tools/tapestryrename/tables.go` and `rename_test.go`, which name `internal/shedrecipe/registry_test.go`: survives. `substitutionKeys` reads its table key as a string and no file, and if the file goes the tool's table is historical.
- D5 versus the PATTERN-run-fsm and PATTERN-shed-driver citations: survives, since those tests are kept.
- D6 and D7 versus the landing's baseline lowering: survives, since the landing lowers baselines and never raises them.
- D8 versus the `internal/loomshed/planwrite_test.go` header comment: covered, since it is in scope (finding 3 concerns the guard, not the comment).

**Tool calls**

1. Grepped for references to the six packages' test files from code and config outside them. The writer's exploration covered docs only.
2. Grepped `cmd/lym` tests and gate config for allowlists naming these packages, to find cross-package guards the record must survive.
3. Read the tree-sitter list's header and grepped loomshed's `NewSlottedIndex` callers, the rename tool's use of `registry_test.go`, budget exemptions and `//lym:watch` patterns on these packages, to confirm finding 1 and the watch paths.
