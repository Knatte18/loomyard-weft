```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: checking that the code the fix changed is correct, its callers still hold, and the tests it added fail when the defect is put back.

no findings

- `dependencyProgram` now returns `"npm"`. Its only path to a caller runs through `farmlisten.DependencyProgram` into `worktreeTree.Dependencies` (`internal/gatecli/farmattempt.go:173`), which hands it to `DependencySource.Program`. There `DependencySource.run` runs it as given. A node-dist row now runs `npm` where it used to run a program named after the row. No caller depends on the empty result.
- `nodeDistRoot`'s new order, input by input:
  - `/usr/bin/nodejs` gives root `/usr` and the system-package refusal.
  - `/usr/bin/node` and `/usr/local/bin/node` still get the system-package refusal.
  - `<dir>/volta/bin/volta-shim` gives root `<dir>/volta`, which is not a system root, so the base-name check refuses it as a shim.
  - `<official>/bin/node` passes both checks and the layout check, and returns its root.
  - `/node` gives root `/`, passes the base-name check and fails the layout check.

  No result is wrong. `callerToolchain`'s handling of `LookPath` and `EvalSymlinks` failures did not change.
- The fixer's own red-check run showed both added tests fail with the defect in place: the row `ADebianNodeReachedThroughItsAlternativesLink` and the moved subtest `ANodeDistributionKeepsNodeAndNpmAlone`.
- The F5 drops leave no `DeriveSeeds` branch untested. pythonimpact's `TestDeriveCards` runs through `importimpact.DeriveSeeds` (`internal/pythonimpact/derive.go:49`). Its rows `ModuleNoFileSpells_Whole`, `SeedNamingNothing_Whole`, `InertSeedOnly_EmptyScope` and `FileSeed_SelectsImporters` cover the resolver-reason, naming-nothing, inert and file-seed branches. The toy fixtures `lonely.x` and `gone.test.x` were removed with the rows that used them, and no remaining row reads them.

Throwaway repositories created: none.

Tool calls:
- Read `internal/farmlisten/language.go:325-340` and grepped for the callers of `DependencyProgram` and `.Program`, to trace who consumes `dependencyProgram`. My context held only its definition sites.
- Grepped for `DependencyProgram(` across `internal` and `cmd`, to find callers outside `farmlisten`. My context held none.
- Read `internal/gatecli/farmattempt.go:160-200`, to see how the one outside caller uses the program. My context lacked that file.
