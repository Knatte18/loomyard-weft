---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/testmain_integration_test.go#seedAccountHome
    summary: seedAccountHome duplicates the logged-in account seeding that internal/loomcli/smoke_helpers_test.go#loggedInAccountEnv already does, against PATTERN-test-isolation's Testkit rule that support two packages use lives in one kit and is never duplicated per package
    fix: "Add a new kit package internal/testkit/accountkit, importing the standard library only, whose one file declares the package doc and an exported func SeedLoggedInAccount(home string) error. It creates filepath.Join(home, AccountDirName) with os.MkdirAll(..., 0o755) and writes filepath.Join(that dir, CredentialsFileName) holding {} with mode 0o600, wrapping each error with what failed (the constants are F2's). In internal/battencli/testmain_integration_test.go, seedAccountHome keeps its lymtemp.MkdirTemp(\"home\") and os.Setenv(\"HOME\", home) and replaces its MkdirAll and WriteFile steps with one accountkit.SeedLoggedInAccount(home) call, returning its error; drop the now-unused path/filepath import. In internal/loomcli/smoke_helpers_test.go, loggedInAccountEnv replaces its MkdirAll and WriteFile steps with accountkit.SeedLoggedInAccount(home), calling t.Fatalf on its error, and keeps returning the HOME and XDG_STATE_HOME entries. Unverified: whether internal/testkit/enforcement_test.go or another scan asks a new kit for anything beyond a stdlib-only import set, such as a doc.go or an allowlist row; read it before adding the package."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/testmain_integration_test.go:59
    summary: "The account directory name \".claude-account1\" and the login file name \".credentials.json\" are repeated literals of names that can go stale, now in two battencli test files and loomcli's helper, against PATTERN-code-conventions' Named constants rule; claudeengine's own constants are unexported and unreachable from these tests"
    fix: "In the internal/testkit/accountkit package F1 adds, declare two exported constants once: AccountDirName = \".claude-account1\", the directory of Claude account 1 under a home, and CredentialsFileName = \".credentials.json\", the file a logged-in account's directory holds. SeedLoggedInAccount uses them. In internal/battencli/accountpick_integration_test.go, replace the literal at line 146 with accountkit.AccountDirName and the literal at line 157 with accountkit.CredentialsFileName. testmain_integration_test.go and loomcli/smoke_helpers_test.go lose their literals through F1's change."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/testmain_integration_test.go:81
    summary: When seedAccountHome fails, TestMain exits 1 without removing the process run directory gitkit.HermeticGitEnv already made, so a failed setup leaves it for a later start's sweep
    fix: "In TestMain's seedAccountHome error branch, call lymtemp.Remove() after printing the error and before os.Exit(1); print a failed removal on stderr as \"battencli: %v\" too, and keep exit code 1."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/battencli/testmain_integration_test.go:50
    summary: "seedAccountHome's doc says tmuxkit.Main points XDG_STATE_HOME at the run directory where the registry lives, but on Windows the registry is under LOCALAPPDATA (standalonestate.UserStateDir), which tmuxkit.Main points there instead"
    fix: "Replace the doc line \"tmuxkit.Main points XDG_STATE_HOME at that run directory,\" with \"tmuxkit.Main points the per-user state directory at that run directory, through XDG_STATE_HOME or on Windows LOCALAPPDATA,\" and keep the next line as it is."
---

### [BLOCKING] Account seeding is duplicated across two packages instead of living in one kit

**Location:** `internal/battencli/testmain_integration_test.go#seedAccountHome`

**Issue:** `seedAccountHome` makes `<home>/.claude-account1/.credentials.json` holding `{}`.
`internal/loomcli/smoke_helpers_test.go:68-79`, `loggedInAccountEnv`, already makes the same directory and file with the same content and mode.
`PATTERN-test-isolation` § Testkit says test support used by two or more packages lives in one kit under `internal/testkit/<kit>/` and is never duplicated per package.
`PATTERN-test-stand-ins` says the same of a stand-in for an outside thing, such as a Claude login: one per boundary, shared through a kit.
The diff adds the second package's copy, so the rule is broken by this change.

### [BLOCKING] Account directory and credentials file names are repeated literals

**Location:** `internal/battencli/testmain_integration_test.go:59`

**Issue:** `".claude-account1"` (line 59) and `".credentials.json"` (line 63) repeat literals already at `internal/battencli/accountpick_integration_test.go:146,157` and `internal/loomcli/smoke_helpers_test.go:71,75`.
`PATTERN-code-conventions` § Named constants requires a name that can go stale to be one named constant, declared once and referenced everywhere.
Production declares them as `numberedConfigDirPrefix` (`internal/shuttleengine/claudeengine/accountconfig.go:30`) and `credentialsFileName` (`internal/shuttleengine/claudeengine/accountpick.go:15`), both unexported, so the tests cannot reference them.
The kit from F1 is the one place the tests' copies can live.

### [LOW] A failed seed leaves the process run directory behind

**Location:** `internal/battencli/testmain_integration_test.go:81`

**Issue:** `gitkit.HermeticGitEnv` has already created the run directory through `lymtemp.CreateTemp` by the time `seedAccountHome` runs.
On a seed failure `TestMain` calls `os.Exit(1)` without `lymtemp.Remove()`, so the directory stays until a later start's `lymtemp` sweep finds its owner dead.
`tmuxkit.Main`'s own early-exit path removes the run directory first so that a refused process leaves nothing behind.

### [LOW] The seedAccountHome doc names XDG_STATE_HOME alone for the registry's location

**Location:** `internal/battencli/testmain_integration_test.go:50`

**Issue:** `standalonestate.UserStateDir` reads `LOCALAPPDATA` on Windows and `XDG_STATE_HOME` elsewhere (`internal/standalonestate/standalonestate.go:132-139`).
`tmuxkit.setTempEnv` points both at the run directory, so the code is correct on Windows.
The doc's claim holds only off Windows.

## Rejected

- No other lens raised a finding.
  The code-tests lens judged the seed non-critical in the rubric's sense, and A1 rules out a red-first test.
  The code-scope lens traced every hunk to the Goal or to A1.

## Focus answers

- Order in `TestMain`: `HermeticGitEnv`'s `lymtemp.CreateTemp` makes the run directory, `seedAccountHome`'s `lymtemp.MkdirTemp` reuses it through `processRun`, and `tmuxkit.Main`'s `lymtemp.Dir` returns the same path.
  Only `tiergate.Selected` and the `spawnPairPush` assignment run between the seed and `tmuxkit.Main`, and neither reads the registry or HOME.
  The registry's first read happens inside `m.Run`, after both variables are set.
- A `{}` credentials file satisfies `loggedIn`, which stats the file off darwin and the directory on darwin and reads no content.
  `seedNumbers` finds `.claude-account1` under the new HOME and registers 1.
  With an empty machine letter map, letter A maps to account 1.
  That is the same seeding `accountpick_integration_test.go` does after `RegisterAccount(1)`.
- Tests that set HOME themselves (`TestResolveWorktreeAccount_WritesOrRefusesTheRow`, `TestReadAgentActivity_ReadsLiveRunsAndTheWaitMarker`) use `t.Setenv`, which restores the seeded home afterwards.
  Both run before the parallel tests resume.
  Git takes its global config from `GIT_CONFIG_GLOBAL`, not HOME, and no battencli test builds or spawns `go` or a `lym` binary.
  On Windows, `claudeHomeDir` reads HOME before `os.UserHomeDir`, so the seed works there too; F4 covers the doc wording.
- The `Root-Cause:` trailer on b7a657d2c names the defect the diff removes, HOME left at the real home.
  The range touches only `internal/battencli/testmain_integration_test.go`, a test file, so no production code changes, as A1 records.
