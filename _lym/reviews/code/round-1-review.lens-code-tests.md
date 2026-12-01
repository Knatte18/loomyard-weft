```yaml
lens: code-tests
outcome: reported
```

Task: work the code-tests lens. For each behaviour the diff adds or changes, name the test that would fail if it broke.

**Per behaviour, the test that pins it**

1. `impactedFor`/`targetsFor` under changedOnly return the changed package alone, and a dependent's guard test goes to `Guards`. Pinned by `TestTargetsFor` row "the changed-only set holds the changed package alone…" (`internal/impactset/targets_test.go`, diff 004 lines 115-126).
2. Under changedOnly, a `cmd/lym` change adds no binary-building package. Pinned by `TestTargetsFor` row "the changed-only set of a cmd/lym change…" (diff 004 lines 127-132).
3. Under changedOnly, a change to `go.mod` still falls back to Whole. Pinned by `TestTargetsFor` row "the changed-only set still falls back on a go.mod change" (diff 004 lines 133-138). Nothing pins the other fallbacks (an unmapped path, a non-ancestor base); they run before the changedOnly branch, so this is no finding.
4. `DeriveChangedTargets` and `deriveTargetSet` are wired into `computeScope`, and a scope `own` key selects them. Pinned by `TestGateTest_Scopes` "--gate with scope own runs the changed package alone…": it asserts tier args `./lib` only, not `./user` (diff 002 lines 109-123).
5. Under scope own, the guard step takes a dependent package's guard test. Pinned by the same case: it asserts `./guardpkg ./user -run ^(TestGuard|TestUserGuard)$`.
6. The stderr line naming scope own. Pinned by the same case, through `strings.Contains` (diff 002 line 124).
7. The run record keeps `computed` as the scope form and `darn-write` as the gate key. Pinned by the same case (diff 002 line 127).
8. `withGateScope` drops `--card` ids for a key of scope own. **None** (finding 2).
9. Under the dotnet and none scopers, scope own behaves as scope diff. **None**, but no new code branch exists: both scopers return before the own branch in `computeScope` (scope.go:245-253). No finding.
10. `decodeGates` accepts scope `own`. Pinned through `templateDefaults` in `config_test.go`: the template now loads `darn-write` and `code-burler-fix` with scope own, and the load must accept them (diff 003 lines 27-30).
11. The unknown-scope refusal lists `own`. Pinned by `TestLoadConfig` row "an unknown scope" (diff 003 line 39).
12. The template gives own to `darn-write` and `code-burler-fix`. Pinned by `templateDefaults` (diff 003 lines 27-30).
13. `MoveWriterKeysToOwnScope` rewrites a diff entry to own and keeps its tiers. Pinned by `TestMoveWriterKeysToOwnScope` row `DiffEntriesMoveKeepingTheirOtherValues`.
14. That rewrite keeps a field `GateKey` does not decode, such as `reports: []`. **None** (finding 3).
15. An entry of another scope stays as it is. Pinned by row `AnEntryOfAnotherScopeStays`.
16. A file with no writer entry, or no `gates`, comes back unchanged. Pinned by rows `NoWriterEntryIsUnchanged` and `NoGatesIsUnchanged`.
17. A second run over an already-moved file is a no-op. **None**: no row feeds scope own as input.
18. YAML that does not parse returns an error. **None**; this is a trust boundary over a hub file.
19. `configreg` registers the gate module's `gate-writer-keys-scope-own` reinterpretation. **None** (finding 1).
20. The help text change in `cli.go` is static prose and exempt.
21. Scope diff still refuses `--diff` and `--tier0-base`, now asserted through `pr-review`. The rewritten rows still pin it (diff 002 lines 100-101).

**Findings**

1. **LOW, consistency.** `internal/configreg/configreg.go:162`: nothing pins the gate module's `OwnScopeReinterpretationID` entry, so dropping the registration fails no test. `configreg_test.go:28-60` pins the order and shape of the beam and batcher modules' `Reinterpretations`. No test names `OwnScopeReinterpretationID` or `gate-writer-keys-scope-own` (grep). Fix: add the gate module's IDs, in order, to the configreg registry test.
2. **LOW, design.** `internal/gatecli/scope.go:125`: nothing pins the new `gateslot.ScopeOwn` case in `withGateScope`, which drops the `--card` ids. Without it, `--gate darn-write --card 1` would take the card form instead of the computed own scope. The only new scope-own case calls without `--card` (diff 002 lines 109-130). Fix: add an assertion that a scope-own key with `--card` runs the computed own scope.
3. **LOW, design.** `internal/gateslot/reinterpret_test.go`, row `DiffEntriesMoveKeepingTheirOtherValues`: the input holds `reports: []`, but the check decodes into `gateslot.GateKey`, which has no `Reports` field. A rewrite that dropped the hub's other values would pass, although the function's contract says "keeping every other value" (`reinterpret.go:96`; `tiers.go:118-127` shows the fields). Fix: assert the rewritten bytes keep `reports: []`, or decode into a map.
4. **NIT, design.** `internal/gateslot/reinterpret_test.go`: no row feeds a file whose entries already hold scope own. Hub reconcile applies the rewrite once behind a marker, so a re-run is unlikely. Fix: add a row expecting no change and no rewrote lines.

Tool calls:
- Grep of the test files for `OwnScopeReinterpretationID`, `MoveWriterKeysToOwnScope`, `scope: own` and `configreg` `Reinterpretations`, to find whether any test pins the registration and the own scope; the manifest had no configreg test file.
