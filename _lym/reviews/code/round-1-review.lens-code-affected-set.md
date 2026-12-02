```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the affected set and whether it is covered**

1. **New `seedAccountHome` and the `HOME` override in `TestMain`** (`internal/battencli/testmain_integration_test.go`).
   - The two enforcement tests `cmd/lym/tmuxisolation_test.go` and `cmd/lym/hermeticenv_test.go` still pass: `TestMain` still calls both `gitkit.HermeticGitEnv` and `tmuxkit.Main`. Covered.
   - Tests in the package that set `HOME` themselves still win through `t.Setenv`. These are `accountpick_integration_test.go:134-135` and `wire_seams_test.go:610`. Covered.
   - The run directory: `lymtemp.MkdirTemp` reuses the run directory that `HermeticGitEnv`'s `lymtemp.CreateTemp` already created, and `tmuxkit.Main`'s `lymtemp.Dir` returns that same path. Covered.
   - `pattern/PATTERN-test-isolation.md` describes the environment `Main` sets. The diff does not change `Main`, so no rule document goes stale. Covered.
   - Another package already seeds the same thing: `internal/loomcli/smoke_helpers_test.go:68-79`, `loggedInAccountEnv`, makes the same `.claude-account1` directory with a `{}` credentials file. **Not covered** (findings 1 and 2).
2. **The account-dir and credentials-file literals** (`testmain_integration_test.go:59,63`). These repeat literals at `accountpick_integration_test.go:146,157` and `loomcli/smoke_helpers_test.go:71,75`. The same names are declared once in production as `numberedConfigDirPrefix` (`accountconfig.go:30`) and `credentialsFileName` (`accountpick.go:15`). **Not covered** (finding 2).
3. **Header comment and `TestMain` doc lines.** Nothing reads or asserts them. Covered.
4. **Commit messages.** The `Root-Cause:` trailer on b7a657d2c names the defect the diff removes: `HOME` left at the real home. There are no `Pattern-Departure:` or `Loosened-Check:` trailers. Covered.
5. **Declared PATTERN changes.** None are declared. **Stencil wording:** no stencil is touched. Nothing to check.

**Findings**

1. **BLOCKING, class `consistency`**, at `internal/battencli/testmain_integration_test.go:54-67`.
   - Summary: `seedAccountHome` repeats the seeding that `internal/loomcli/smoke_helpers_test.go:68-79`, `loggedInAccountEnv`, already does. That breaks `PATTERN-test-isolation` § Testkit: "Test support used by two or more packages lives in one kit package under `internal/testkit/<kit>/` … It is never duplicated per package."
   - Evidence: `pattern/PATTERN-test-isolation.md` § Testkit; `loomcli/smoke_helpers_test.go:70-78` makes the same directory and file with the same `{}` content.
   - Fix: move the step "make `<home>/.claude-account1` holding a credentials file" into one kit under `internal/testkit/`. The kit imports only stdlib, which the kit import rules allow. It takes a directory and returns an error so `TestMain` can call it. Both `seedAccountHome` and `loggedInAccountEnv` then call it.
2. **BLOCKING, class `consistency`**, at `internal/battencli/testmain_integration_test.go:59,63`.
   - Summary: `".claude-account1"` and `".credentials.json"` are repeated literals of names that can go stale. They now appear in two battencli test files and in loomcli's helper. That breaks `PATTERN-code-conventions` § Named constants: "one named constant, declared once and referenced everywhere, never a repeated literal."
   - Evidence: `pattern/PATTERN-code-conventions.md` § Named constants; `accountpick_integration_test.go:146,157`; `loomcli/smoke_helpers_test.go:71,75`; `claudeengine/accountconfig.go:30` and `accountpick.go:15` declare them unexported.
   - Fix: declare them once in the kit from finding 1 and reference them from every test seeding site.

Out of my lens, for the handler: the `seedAccountHome` doc says the registry is under `XDG_STATE_HOME`. On Windows it is under `LOCALAPPDATA` (`standalonestate.go:138`), which `tmuxkit.Main` also points at the run directory.

**Tool calls**

1. grep for `seedAccountHome`, `claude-account1` and `HOME` in TestMain files and rule docs, to find other seeding sites and rule docs mentioning `HOME`. The manifest covered battencli only.
2. Read `internal/loomcli/smoke_helpers_test.go` around `loggedInAccountEnv`, which the first grep found and the manifest lacked.

I created no throwaway repositories.
