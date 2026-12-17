```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** correctness check of the code the fix changed (`DirNames` moved from `shellguard` to its caller).

**Findings**

- **LOW:** `internal/shuttleengine/config.go:146` (`withStrayLymDirs`, the `DirNames:` value): no test catches a wrong or missing value here.
  - **Cause:** the names used to be hardcoded in `shellguard`, so its row tests covered what production rendered. `sampleStray` in `rows_test.go` now supplies its own literal `{"_lym", ".lym"}`, and grep finds no test of `withStrayLymDirs` or of a runner with a subdirectory anchor.
  - **What breaks if the field is dropped:** `strayLymDirsPattern` gets no spellings and builds the group `()`. The row then refuses far more than the lym directories (for example any redirect to a `/…` path, `>/tmp/y`), and every existing test still passes. I traced this from the code and did not run it.

**Otherwise correct**

- With `DirNames = [LymDirName, DotLymDirName]`, `strayLymDirsRow` builds the same `rootDirs`, steer, notice and pattern as before. `Check()` builds its row from the same value.
- `config.go:146` is the only production constructor of a `StrayLymDirs` with a `Root`. The other callers pass the zero value or forward `cfg.StrayLymDirs`.
- The added slice field leaves no broken comparison: the gate's vet compiled the packages the change reaches, with their tests.

**Note outside my lens:** the deny/allow rows are in `rows_integration_test.go`. The gate output the parent showed lists tier0 and the guard steps, and does not show that the `shellguard` integration tier ran.

**Extra tool calls**

- One grep for `StrayLymDirs` literals, field reads and `withStrayLymDirs` across the Go sources. The earlier grep outputs in my context were truncated and did not show all constructors or tests.

No throwaway repositories created.
