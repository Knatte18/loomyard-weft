```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry or to an Added after Discussion entry.

**Decisions** (the record holds no plan, so these are the goal points under `## Goal` plus the added entries):

- **G1: the Hello's Go version, git and tmux lines, and packages.** Built by C1, C5 (`machine.state`, `readToolLines`) and C10. The Hello reports packages named on an earlier connection, as the summary explains.
- **G2: GOROOT sent once with every link resolved, kept in the Go directory by version.** Built by C1, C2, C4, C5 (`openGoStream`, `storeGo`, `goVersions`), C7, C11 and C17.
- **G3: the caller names gcc, git, tmux and jq for loomyard.** Built by C8 and C9.
- **G4: install through the installer seam before any grant, with D8's argv and environment.** That covers the `apt-get update` and install argv, `DEBIAN_FRONTEND`, the named 300 s constant and the 5 s update retry. Built by C5 (`installer`, `aptInstallArgs`, `aptEnv`, `AptLockBound`, `AptRetryPeriod`) and C6.
- **G5: the package-name rule.** Built by C5 (`validPackageName`, checked in `installer.install`).
- **G6: a failed install marks the farm down for that caller.** Built by C3 and C6.
- **G7: the apt-get stand-in and its tier1 contract test, as the Constraints give them.** Partly built by C14 and C18. The `apt-get -s install` half of the contract test is missing; see finding 1.
- **G8: the root apt-get recordings committed under `internal/farmserve/testdata/apt-get/`.** Built by C13.
- **Exports: the installer seam and the provisioning state in the Hello.** Built by C1, C5 and C18 (`-test-apt-get` is the seam).
- **A1, Septim recordings for D9, D11 and the stand-ins.** No change in the range builds it, and none is needed. Those recordings already sit at the base under `internal/farmserve/testdata/probes/`, and the Goal takes them from farm-start-probes.
- **A2, Septim runs Ubuntu 26.04.** Built by C13 (the recordings name Ubuntu 26.04.1 and apt 3.2.1).
- **A3, proceed without the root apt-get recordings.** A4 replaces it, so nothing is owed.
- **A4, use the root apt-get recordings from Septim.** Built by C13 (verbatim copy, `SOURCES.md` with the script) and C14 (the D8 tests, the held-lock retry included).

**Changes:**

- **C1, farmwire protocol 3.** Hello fields, `Provision` and `ProvisionState`, frames 13–16, `RunRequest.GoVersion`, `NewGoWriter` and the frozen-doc note on Hello. Traces to G1, G2 and G6.
- **C2, farmlisten `provision.go`.** `CallerGo`, `sendsGo`, `writeGoRoot` and the provision goroutine in `accept.serve`. Traces to G2.
- **C3, farmlisten provision state.** Handling of `FrameProvisionState`, `Farm.Provisioned` and `Farm.Down`, the `DownReason` case and the `newRelay` refusal. Traces to G6.
- **C4, farmlisten socket stamps `RunRequest.GoVersion`.** Traces to G2 (the kept version is used).
- **C5, farmserve `provision.go`.** The rule, the bounds, the installer, the dpkg reader, `machine` and `storeGo`. Traces to G1, G2, G4 and G5.
- **C6, farmserve connection.** The provision gate before leases, `queueLease` refusal on down, and `serverCtx` for the install. Traces to G4 and G6.
- **C7, runner Go selection.** `findGo`, the `-go-dir` launch flag, the `lymfarm commands` Go-directory argument and `RunnerOptions.GoDir`. Traces to G2.
- **C8, gateslot `gate.farm.packages`.** The `FarmConfig.Packages` key, its constant, its guard category and the template default. Traces to G3; the constraint "new keys are classified in ConfigSpec" forces the classification.
- **C9, gatecli farm listen wiring.** `CallerGo` plus `Provision` from config. Traces to G2 and G3.
- **C10, `gitexec.VersionLine`.** Traces to G1; PATTERN-gitrepo-client-boundary forces it.
- **C11, `lymdirs.FarmGoIncomingPattern`.** Traces to G2; PATTERN-lym-files forces it.
- **C12, `docs/overview.md` paragraph.** Forced by C2, C8 and C9 (user-facing doc).
- **C13, apt-get recordings, `SOURCES.md` and the dpkg `neve-status` with `sources.yaml`.** Traces to G8, A2 and A4. The dpkg recording backs the stand-in tests under G7.
- **C14, new tests.** The installer stand-in, the held-lock retry, the server install before grant, `TestAptGetUpdateContract`, the dpkg contract, the Go send and run, and the tier0 rule, bounds and readers tests. Traces to G7 and A4.
- **C15, test edits for protocol 3, the template default and the Hello shape.** Forced by C1 and C8.
- **C16, `prepareInstallDirs` takes `goDir`, and `Options.GoDir`, `DpkgStatus`, `AptGet` and `ToolLines`.** Forced by C5 (the seams) and the non-root test mode in the Constraints.
- **C17, `unpackFiles` refuses symlinks in the Go stream.** Traces to G2's bound (the distribution is kept only under the Go directory, with no link escape).
- **C18, lymfarm `-test-apt-get`, `-test-dpkg-status` and the test-root Go directory.** Traces to G7 (installer seam stand-in), as the Constraints' test-only option.

No change lacks a decision.

**Findings:**

1. **MEDIUM, decision.** Location: `internal/farmserve/apt_integration_linux_test.go:227`, `TestAptGetUpdateContract`.
   - **Summary:** G7's tier1 contract test is only half built. The Goal asks for the stand-in and contract test "as the Constraints give them". The Constraints and Acceptance criteria require the same test to run the real `apt-get -s install` of a package the sources lack. That run must then compare its exit code and the package it names with that answer's recording. The diff runs only `apt-get update`, and no test in `internal/farmserve` runs `-s install`. A grep for `apt-get -s` and `"-s"` across the package's `*_test.go` files finds nothing.
   - **Why the writer left it out:** `_lym/landing/summary.md` (section "No `apt-get -s install` contract") says no matching answer was recorded. The record's Open risks recording list does not name one either. So building it needs either a new recording made on the farm or a parent ruling to drop that half.
   - **Fix:** leave the code in place and defer to the run's parent. The parent either supplies a recording of `apt-get -s install <missing package>` or rules the half out of scope, filing a board note for a new task. Hand-writing the answer is not an option, since recorded data is never hand-written.
   - **Evidence:** decision record `## Constraints`, the apt-get bullet ("The same test runs the real `apt-get -s install` of a package the sources lack…"), and `## Acceptance criteria`, Stand-ins. Diff 004, lines 227–282. Summary lines 1085.

Tool calls:
1. `git ls-tree` of the base's `internal/farmserve/testdata` and a grep for an `apt-get -s` test. My context lacked whether A1's recordings already existed at the base, and whether any test outside the diff pieces runs `-s install`.
