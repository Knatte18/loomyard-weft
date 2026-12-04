---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/farm-dotnet-live-trial.md:8
    summary: The diff acts on the farm-dotnet-live-trial study, making dotnet start on the farm and replacing the silent report line it quotes, but leaves the study's preamble outcome and its index entry unchanged, which PATTERN-research-preamble forbids.
    fix: "In docs/research/farm-dotnet-live-trial.md, extend the preamble's `outcome` (lines 8-12) with a clause before the closing \"a shared build on the farm and the timed farm runs are still open.\", saying that dotnet then failed to load libcoreclr.so for want of libunwind, that the farm now installs libunwind8 and libicu-dev for a .NET caller, and that the gate's report now names a silent farm run's last error line. Make the same addition to the study's outcome line in docs/research/README.md (lines 241-244), so the two outcomes agree. Keep `status: open` in both, since the shared build and the timed farm runs are still open, and leave the rest of the report as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/failurereport.go:61
    summary: "errorWord's case-insensitive `\\berror\\b` matches MSBuild's closing count lines such as `1 Error(s)` and `Build failed with 1 error(s)`, so for a silent .NET farm run whose build failed, lastErrorLine names the count line instead of the compiler error above it."
    fix: "In internal/gatecli/failurereport.go, change errorWord so it matches only a line stating an error, never a count: `(?i)\\berror(\\s+[A-Z]+[0-9]+)?\\s*:`, which matches `error: libunwind-x86_64.so.8: ...` and `Foo.cs(3,5): error CS1002: ; expected` but not `1 Error(s)` or `Build failed with 1 error(s)`. Update its doc comment to say it matches `error:` or `error <code>:`. In TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine (internal/gatecli/failurereport_test.go), add a row of a farm run whose log is `Foo.cs(3,5): error CS1002: ; expected\\n    0 Warning(s)\\n    1 Error(s)\\n`, wanting `[]string{\"Foo.cs(3,5): error CS1002: ; expected\"}`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/apt_integration_linux_test.go#TestProvisionInstallsAMissingPackageBeforeAnyGrant
    summary: No test pins that machine.provision installs a .NET caller's runtime libraries; TestProvisionPackages checks the helper alone, so reverting provision.go:462-463 to request.Packages, the bug this task fixes, leaves every test green.
    fix: "Pin the wiring in an existing provision flow test of internal/farmserve/apt_integration_linux_test.go rather than a new top-level test: build a machine as TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall does (aptStandIn for update and install, dpkgStatusRecording, tool lines above the floor such as `git version 2.53.0` and `tmux 3.6a`), call m.provision with farmwire.Provision{Toolchain: farmwire.Toolchain{Language: farmwire.LanguageDotnet}, Packages: []string{\"jq\"}}, nil stream and empty staging, and assert installed equals []string{\"jq\", \"libunwind8\", \"libicu-dev\"} with an empty cause. The recording testdata/dpkg/neve-status holds none of jq, libunwind8 or libicu-dev, which a grep confirmed. Whether this fits best as a row of TestProvisionInstallsAMissingPackageBeforeAnyGrant or of the floor test is unverified: the former's table shape was not read."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/failurereport.go:99
    summary: The board entry asks that a farm tier run ending with no test read names its log's last error line, but tierFailedRun also requires the run to have no cause line, so a .NET farm run that read no test and timed out, was memory-stopped or left stray files gets no error line.
    fix: "In internal/gatecli/failurereport.go, drop `len(failed.causes) == 0` from `silent`, so a farm run that read no test and has no failure or output line lists its log's last error line under `its output:` after its causes. Update the doc comment above tierFailedRun (\"gave no failure, cause or output line\") to \"gave no failure or output line\", and the gatecli doc.go line it added to match. In TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine, change the row AFarmRunWithACauseListsNone to AFarmRunWithACauseListsTheLastErrorLine, wanting []string{loadError}."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/failurereport_test.go:333
    summary: The diff adds a second narrow top-level test of tierFailedRun beside TestTierFailedRun_NamesTheModuleOfItsRunDirectory (failurereport_test.go:305), where one table-driven TestTierFailedRun could hold both.
    fix: "In internal/gatecli/failurereport_test.go, merge TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine and TestTierFailedRun_NamesTheModuleOfItsRunDirectory into one table-driven TestTierFailedRun, each row giving its tierResult and root and the fields it expects (unparsed, modulePath, moduleDir), keeping every existing row's expected literals. Unverified: that the merged test still fails when either behaviour is broken; check by reverting each branch once."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/dial.go:34
    summary: The dialer.named field doc, the namedPackages doc (dial.go:73) and the package doc's Hello paragraph (doc.go:153) still say the remembered list is the packages the caller named, but connection.go:208 now remembers those of the caller's language too.
    fix: "In internal/farmserve/dial.go, reword the `named` field doc (line 34) to \"named are the packages the caller's last Provision asked for, its language's own included, which the next Hello reports on; mu guards it.\", and the namedPackages doc (line 73) to \"namedPackages returns the packages the caller's last Provision asked for, its language's own included.\" In internal/farmserve/doc.go line 153, change \"of those the caller named on its last connection\" to \"of those the caller's last connection asked for, its language's own included\"."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/failurereport.go:80
    summary: The failedRun.unparsed field doc, the renderFailureReport doc (failurereport.go:226-227) and the vstestCounter.Unparsed doc (counters.go:690) still describe unparsed as the run's first output lines and the log pointer as the only fallback, though a silent farm run now lists its log's last error line there.
    fix: "In internal/gatecli/failurereport.go, reword the unparsed field doc (line 80) to \"unparsed are the first lines of the run's output no test event carried, or a silent farm run's last error line, listed when no failure was read.\", and in the renderFailureReport doc (lines 226-227) say that a run lists those lines, a silent farm run its log's last error line, or else that its log holds the cause. In internal/gatecli/counters.go line 690, reword to \"Unparsed returns nil: a VSTest run's output is all text, so the failure report reads its log instead.\""
---

### [BLOCKING] The study the diff acts on keeps a stale preamble and index entry

**Location:** docs/research/farm-dotnet-live-trial.md:8 and docs/research/README.md:241

**Issue:** The study's "What would let the trial run" asks first to make `dotnet` start in a farm run on Septim, and its "Other observations" quote the report line "no failing test or error line was read from its output; its log holds the cause".
This diff does both: the farm installs the libraries whose absence stopped `dotnet`, and a silent farm run's report now names the error line.
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change.
Both still name only the umask fix.

### [MEDIUM] errorWord picks MSBuild's error count over the error

**Location:** internal/gatecli/failurereport.go:61

**Issue:** `(?i)\berror\b` matches `Error(s)`, since `(` is a word boundary.
A `dotnet test` whose build fails prints the compiler errors and then a count line, `1 Error(s)` or `Build failed with 1 error(s)`.
The VSTest counter reads no test and keeps no unparsed output, so the run is silent and `lastErrorLine` names the count line, which says nothing of the cause.

### [MEDIUM] No test pins that the provision installs the .NET libraries

**Location:** internal/farmserve/apt_integration_linux_test.go#TestProvisionInstallsAMissingPackageBeforeAnyGrant

**Issue:** `TestProvisionPackages` checks the list helper.
The provision flow tests send only language-less Provisions, so the call at `internal/farmserve/provision.go:462` could go back to `request.Packages` with every test green, and the missing-libunwind failure would return.

### [LOW] The error line is narrowed to runs with no cause

**Location:** internal/gatecli/failurereport.go:99

**Issue:** The board entry's second idea covers every farm tier run that ends with no test read.
The code also requires no cause line, so a timed-out or memory-stopped .NET farm run with no test read still shows no error line from its log.
The change description does not name this narrowing.

### [LOW] Two narrow tests of tierFailedRun

**Location:** internal/gatecli/failurereport_test.go:333

**Issue:** The new test and `TestTierFailedRun_NamesTheModuleOfItsRunDirectory` both test `tierFailedRun` through its returned `failedRun`; one table-driven test holds both.

### [LOW] Farm-side docs still call the remembered packages the caller's own

**Location:** internal/farmserve/dial.go:34

**Issue:** `connection.go:208` now remembers `provisionPackages(request)`, so the Hello reports on the language's packages too, while `dial.go:34`, `dial.go:73` and `doc.go:153` say it reports on the packages the caller named.

### [LOW] gatecli docs miss the new use of unparsed

**Location:** internal/gatecli/failurereport.go:80

**Issue:** The `unparsed` field, `renderFailureReport` and `vstestCounter.Unparsed` docs describe the log pointer as the report's only fallback for a VSTest run, which a silent farm run no longer gets when its log holds an error line.

## Rejected

- Package names: `libunwind8` and `libicu-dev` exist under those names on current Debian and Ubuntu releases, and a missing one fails the provision with the packages and apt's `E:` line named, so no finding.
- Merge danger `two-way`: the diff changes no record or board format, config meaning or data; the extra Hello entries change no decision of the listener, which sends its Provision on every connection.
- Go path: `provisionPackages` returns a clone of the named list for a Go caller, so it is unchanged.
- Root-Cause trailers: each names the defect its commit removes, and the two commits cover the board entry's two ideas.
- Docs naming tooling: `docs/gate-farm.md` and `docs/overview.md` name the hub and `gate.farm.packages`, which are the repository's own subject.
- Long or empty logs: an empty log or one with no error line keeps the old pointer line, and `capLine` bounds a long line at 300 bytes.
