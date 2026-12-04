```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what calls, reads or asserts it, and report any member the diff leaves wrong.

**Affected set, per change**

- **`lymdirs.FarmToolchainLiveLockName` and `FarmToolchainStoreLockName` (new):** used by `provision.go` (`holdToolchainParent`, `storeToolchain`) and `serve_test.go` (`TestRun`). Both names live in `lymdirs`, as PATTERN-lym-files asks. Covered.
- **`holdToolchainParent` replaces `removeToolchainStaging` in `serveHeld`:**
  - The `Run` doc comment (`serve.go:138-140`) is updated.
  - The farmserve `doc.go:171-175` paragraph is updated.
  - The staging rows in `TestRun` (`serve_test.go:427-470`) are updated.
  - `provision_integration_linux_test.go:63` ("want none left") runs one sole server, so it is still correct.
  - `update_test.go:419` checks update leftovers, which this change does not touch.
  - Covered.
- **The `toolchainStoring` mutex becomes the store file lock:** the mutex field is gone, with no remaining reference in the package. The `doc.go` sentence on the store lock is added. Covered.
- **`lymfarm serve -test-toolchains`:**
  - The flag-list doc in `cmd/lymfarm/main.go:52` is updated.
  - The gatecli callers (`farmrun_integration_linux_test.go` `startServer`, `farm_integration_linux_test.go` auth `startServer`) pass it.
  - The flag's name is now written twice: as the literal `"test-toolchains"` in `main.go` and as `farmToolchainsFlag` in the gatecli test. Finding F1.
- **The second server in `refuseASecondFarmAndDrain` now shares `r.testRoot`:** the comment at `farmrun_integration_linux_test.go:529` is rewritten, and the old "would sweep the Go distribution" note is gone. Covered.
- **Repository rules:**
  - PATTERN-lym-files: the lock paths go through `lock` and are named in `lymdirs`, and the temp directory is made through `lymtemp.MkdirTemp`. Covered.
  - PATTERN-test-isolation: servers start only through `lymbin.StartFarm`. Covered.
  - PATTERN-code-conventions, named constants: F1.
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit messages:** neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. Neither makes a measurement claim. Nothing to flag.

**Findings**

- **F1**
  - Severity: BLOCKING
  - Class: consistency
  - Location: `internal/gatecli/farmrun_integration_linux_test.go:66-67` and `cmd/lymfarm/main.go:208`
  - Summary: the new serve flag's name is declared twice. `main.go` registers the literal `"test-toolchains"`, and the gatecli test declares its own `farmToolchainsFlag = "-test-toolchains"`. PATTERN-code-conventions' "Named constants" rule asks for one named constant, declared once and referenced everywhere.
  - Fix: declare the flag once in a package both sides already import, the way `farmwire.SlotsFlag` and `SwappedFlag` are shared (`internal/farmwire/pairing.go:27-36`). Then use that constant in `serveOptions` (through `strings.TrimPrefix`, as `SlotsFlag` is used) and in the gatecli tests.
  - Evidence: `cmd/lymfarm/main.go:208` (`flags.String("test-toolchains", ...)`), `farmrun_integration_linux_test.go:67`, `pattern/PATTERN-code-conventions.md` "Named constants".
  - Note: the other `-test-` flags are already repeated literals, which is older debt. This diff adds a new name, written twice.

No throwaway repositories were created.

Tool calls:
1. A grep of the repository's Go and markdown files, plus `docs/`, `PATTERN.md` and `pattern/`, for staging-directory wording, `toolchainStoring`, the new lock names and the flag. My context had not searched for docs, tests or rule files outside the files I had read.
2. A grep of the remaining farmserve staging mentions, the farm file names in PATTERN-lym-files, and the flag constants in farmwire. I needed this to tell whether the other matches were stale and where a shared flag constant already lives.
