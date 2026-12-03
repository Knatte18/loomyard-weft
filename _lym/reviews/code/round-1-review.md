---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/farmlisten/dependencies.go#WorktreeDependencies
    summary: "The hub side, the wire package and gatecli pick each language's behaviour by switch or if on a language literal instead of one table keyed by language, breaking PATTERN-code-conventions (No hard-coded choice) and the board entry's ask that Python fit without a redesign."
    fix: "Give the hub side one table keyed by farmwire.Language, as farmserve's `languages` map does. In internal/farmlisten, declare an unexported interface with one method per part: read a worktree's dependencies (today worktreeModules / worktreePackages), build the archive of missing ones (moduleArchive / packageArchive), read the caller's toolchain and root (the two CallerToolchain arms), and keep a distribution entry (the writeToolchainRoot keep filter). Give it a `map[farmwire.Language]<interface>` with go and dotnet rows. WorktreeDependencies, DependencySource.Archive, CallerToolchain and writeToolchainRoot then look the row up and refuse a language with no row, with no switch or if on a language. In internal/farmwire/dependency.go, replace the switches in Language.HeldFiles and IsDependencyFile and the `l != LanguageDotnet` test in IsHeldMarker with a lookup in one unexported table keyed by Language, holding a heldFiles, isFile and isMarker func per row. In internal/gatecli/farmroute.go, turn farmLanguage into a lookup in a map keyed by gate.scoper (gateslot.ScoperDotnet maps to farmwire.LanguageDotnet, any other scoper to Go). Replace the `tree.language == farmwire.LanguageGo` test in runFarm with a value of the hub-side row, such as whether the row runs the request's go binary. In internal/farmserve/runner.go:108, replace `request.Toolchain.Language != farmwire.LanguageGo` with a method on the `language` interface, such as `prebuilds() bool`, true for goLanguage and false for dotnetLanguage. Then correct the Design decisions bullet in _lym/landing/summary.md that says Python needs only a third `language` implementation and a Language constant, so it names the rows a new language adds."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/provision.go#CallerToolchain
    summary: "The .NET SDK is read once, in the listener's cwd (the anchor of whichever worktree started it), and stamped on every run. A worktree whose global.json selects another SDK runs on the farm without it and fails red instead of falling back."
    fix: "Add a dir parameter to CallerToolchain and runToolchain, and set cmd.Dir to it, so `dotnet --version` and `--list-sdks` honour the global.json of that directory. In internal/gatecli/farm.go runFarmListen, pass the location's anchor path, which keeps today's choice for the listener's provision. In internal/gatecli/farmattempt.go runFarmAttempt, set farmRequest.Toolchain from CallerToolchain(ctx, the tree's language, request.root). In internal/farmlisten/socket.go serveClient, replace the unconditional `start.RunRequest.Toolchain = h.opts.Provision.Toolchain`: when the request names a version and it differs from h.opts.Provision.Toolchain, call client.refuse with a reason naming both versions and the way forward (restart the listener from a worktree on that SDK, or keep the tier local). Otherwise set it as today. Unverified: that a refusal sent at this point makes the gate call run the tier on local slots; only socket.go:190-232 was read."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/farmlisten/dependencies.go#worktreePackages
    summary: "A .NET project with no obj/project.assets.json (never restored) or a stale one, and no packages.lock.json, names none or the wrong packages. The run goes to the farm, its restore there reaches for a feed it cannot reach, and the tier fails red instead of staying on the hub."
    fix: "In worktreePackages, also note each project file (`*.csproj`, `*.fsproj`, `*.vbproj`) the walk meets outside the skipped directories. After the walk, for each project directory that holds no packages.lock.json, return an error unless `obj/project.assets.json` exists beside the project file and its modification time is not before the project file's. Name the project and the way forward, `run dotnet restore in the worktree`, so farmDependencies keeps the run local with that cause. Add a row to TestWorktreeDependencies with a project file and no assets file, expecting that error. Unverified: that an ignored obj/ directory is left out of the tree stream the farm gets, and that internal/gatecli's failedOnShortage markers do not already class a NuGet feed failure as no verdict; neither was read."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/namespace_integration_linux_test.go#TestRunnerNamespacesAndMounts
    summary: "The disk=read-only assertion the test held at the review base is now skipped wherever writableDiskDir finds no writable disk directory, and no commit of the range carries a Loosened-Check trailer naming it and a measured cause."
    fix: "Add a commit to the branch whose message carries the trailer `Loosened-Check: TestRunnerNamespacesAndMounts disk=read-only is asserted only where writableDiskDir finds a writable disk directory; measured: run from a farm, the package directory lies in the RAM root, a tmpfs the runner keeps writable, so the check reported disk=writable`. Leave the test code as it is. Unverified: that the test still fails when the runner leaves a disk writable on a machine where writableDiskDir returns a directory."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gaterun/child.go#newChildMarker
    summary: "Five robustness fixes trace to no goal point and no Added after Discussion entry: the marker token, the commands process started without the inherited run marker, the ETXTBSY probe retry, writableDiskDir and RestartListener. The marker token also changes the marker of every local gate run."
    fix: "Leave the code in place and defer this to the run's parent; the choice is the parent's, outside the fixer's write surface. Either rule the five fixes in scope, if the farm's own tests needed them to pass this task's gate, or split them into a task of their own and revert them here (commits fb465c4fa, 9e4cfc30d, 3931882cd, 62277fbb2 and 0b77d0fa0)."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gaterun/child.go#newChildMarker
    summary: "The random token in the tied-child marker fixes a sweep that killed a farm run's own commands process (commit fb465c4fa), and no test would catch its loss."
    fix: "Expose newChildMarker and childMarkerToken through internal/gaterun/export_test.go, creating it if absent with `package gaterun`. Add a tier0 test that calls newChildMarker and asserts the result has the form `LYM_GATE_CHILD_<os.Getpid()>_<token>_<n>=1`, where token equals childMarkerToken, is non-empty and matches `^[A-Z2-7]+$`. Without the token, a marker another PID namespace's gate of the same pid and number left is matched as this process's own."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/dependencies_test.go#TestReceiveDependencies
    summary: "No test pins that a NuGet package's marker file is installed after its other files, the order that keeps a concurrent run from taking a partial package for a whole one. `.nupkg.metadata` sorts before `lib` in the walk, so dropping the deferral installs it first and no row fails."
    fix: "Add a row to TestReceiveDependencies with language dotnet and files {dllFile: \"dll\", marker: \"{}\"}. Its prepare writes a regular file at `newtonsoft.json/13.0.3/lib` under the cache, so makeOwnedDirs refuses the dll's directory. It sets wantErr to \"is no directory\" and wantAbsent to the marker path, so the stream that failed before its last regular file leaves no marker."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:75
    summary: "The Merge danger door is two-way, but the diff changes a format another binary reads: the farm protocol between lym and lymfarm, with ProtocolVersion 7, renamed JSON keys in Provision, LeaseRequest, LeaseAnswer and RunRequest, and the runner flag and commands argument lymfarm reads."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the door line to `**Door:** one-way`."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:76
    summary: "The blast radius names the farm, but the diff also changes the tied-child marker every local `lym gate test` sets and sweeps (internal/gaterun/child.go), and which vstest tiers leave this machine (internal/gatecli/farmroute.go)."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the blast radius line to `**Blast radius:** gate`."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/dependencies.go#worktreePackages
    summary: "One unreadable directory, or one undecodable packages.lock.json or obj/project.assets.json anywhere in the worktree (a test fixture included), fails the whole walk, and every tier of the hub then stays on this machine."
    fix: "In worktreePackages, add `testdata` to skippedDirNames. In the WalkDir callback, when err is non-nil for a directory entry and errors.Is(err, fs.ErrPermission), log it at Debug through internal/logger and return filepath.SkipDir instead of the error. Keep the error for a lock or assets file that does not decode outside testdata, since skipping it would send the run with packages missing."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#farmRoute
    summary: "A vstest tier on the farm counts every invocation's output with one vstestCounter, and nothing calls startInvocation. A summary or failure block one invocation leaves open carries into the next, which the local path resets in runCommandStep."
    fix: "In farmRoute, let a vstest tier go to the farm only when the run has at most one invocation: change the counter clause to `(run.tier.Counter == counterGoJSON || run.tier.Counter == counterVSTest && run.tier.Results == \"\" && len(run.invocations) <= 1)`. Add a row to TestFarmRoute for a vstest tier with two invocations staying local. Update farmRoute's doc comment and the matching line of internal/gatecli/doc.go. Unverified: whether the farm's output stream marks invocation boundaries the client could reset on instead; the farm runner's output path was not read."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/dependencies_test.go#TestExactVersion
    summary: "TestExactVersion tests the unexported helper exactVersion, which TestWorktreeDependencies already reaches through an assets file's exact and open download ranges."
    fix: "Delete TestExactVersion and the ExactVersion line of internal/farmlisten/export_test.go. Add its distinct cases to the assets fixture of TestWorktreeDependencies as further downloadDependencies entries, `[6.0.36,6.0.36]` named and `[1.0, 2.0]` left out, and extend the dotnet row's want list."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go#TestFarmLanguage
    summary: "TestFarmLanguage is a narrow test of the scoper-to-language helper; TestFarmDependencies, which runs only the Go path, can hold it as a scoper column."
    fix: "Delete TestFarmLanguage. Add a scoper column to TestFarmDependencies in internal/gatecli/farmchoice_test.go, set on the execution's cfg.Scoper. Add a row with gateslot.ScoperDotnet and a worktree holding one packages.lock.json that names one package, expecting one dependency and no cause."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lymfarm/main.go:33
    summary: "The lymfarm package doc and its unknown-mode usage line still name `<Go directory>`, a `-go-dir` flag and a test root holding `<dir>/go`, which the diff renamed to the toolchain parent, `-toolchain-parent` and `<dir>/toolchains`."
    fix: "In cmd/lymfarm/main.go, rewrite the doc lines 33-34 to `lymfarm commands <run directory> <toolchain parent>` and the `-toolchain-parent` flag naming the directory that holds each language's toolchain directory. Change line 46 to say the test root puts the toolchain parent at `<dir>/toolchains`. Change `<Go directory>` to `<toolchain parent>` in exitUnknown's way forward at line 137."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/serve.go:133
    summary: "Run's doc still says it creates the Go directory and removes the staging directories left in the Go directory, where the diff now acts on each language's toolchain directory."
    fix: "In internal/farmserve/serve.go Run's doc comment, replace `creates the Go directory, which every user may read` with `creates each language's toolchain directory, which every user may read`. Replace `left in the Go directory` with `left in any language's toolchain directory`."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:541
    summary: "The gatecli farm-run paragraph still says a request names the module versions of go.sum and sends them from the module cache after `go mod download`. It names neither .NET packages nor the `dotnet restore` way forward."
    fix: "In internal/gatecli/doc.go lines 541-546, say a farm request names the dependencies of the hub's language that the worktree names: Go's module versions of its go.sum, or .NET's NuGet packages of its lock and assets files. The run sends those the farm lacks from this machine's dependency cache before the tree. For Go it first runs `go mod download` for those the cache lacks. A .NET package the global packages folder lacks keeps the tier local, naming `dotnet restore`. Keep the frame-cap and fallback sentences."
  - id: F17
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmattempt.go:85
    summary: "worktreeTree's env comment still says `that go command's environment`, and rerunOnFarm's doc (farmroute.go:240) says the rerun `neither resends modules`, though both now cover any language's dependencies."
    fix: "In internal/gatecli/farmattempt.go:85, change the comment to `env is that program's environment; nil means this process's.` In internal/gatecli/farmroute.go:240, change `neither resends modules` to `neither resends dependencies`."
---

### [BLOCKING] The language seam is a table on the farm side only

**Location:** internal/farmlisten/dependencies.go#WorktreeDependencies
**Issue:** PATTERN-code-conventions requires that "a language is a row in a table keyed by its name ... no code path branches on a language literal outside it", and that "a new language is a new row, never a new branch in the callers".
`internal/farmserve/language.go` follows it.
The hub and wire code it pairs with do not.
- `WorktreeDependencies` and `DependencySource.Archive` (dependencies.go) switch on `farmwire.LanguageGo` and `LanguageDotnet`, and so does `CallerToolchain`.
- `writeToolchainRoot` (provision.go) tests `toolchain.Language == farmwire.LanguageDotnet`.
- `Language.HeldFiles` and `IsDependencyFile` switch on the language, and `IsHeldMarker` tests `l != LanguageDotnet` (farmwire/dependency.go).
- `farmLanguage` and `runFarm` (gatecli/farmroute.go) branch on `gateslot.ScoperDotnet` and `farmwire.LanguageGo`.
- `runRequest` (farmserve/runner.go:108) branches on `farmwire.LanguageGo`.

A third language needs a new branch in each of these.
The board entry asks for "One language seam ... each owning those four parts" and "Shape the seam so Python fits later without a redesign".
The change description's claim that Python needs only "a third `language` implementation and a `Language` constant" does not hold.
The affected-set and scope lenses raised this independently; it is kept once here.

### [MEDIUM] The SDK the farm gets comes from the listener's worktree, not the run's

**Location:** internal/farmlisten/provision.go#CallerToolchain
**Issue:** `runToolchain` sets no `cmd.Dir`, and the listener is spawned with `cmd.Dir = location.AnchorPath()` (internal/gatecli/pair.go:436-437).
So `dotnet --version` resolves global.json for whichever worktree started the listener.
`serveClient` then overwrites every run's `Toolchain` with that one (socket.go:215), and `writeToolchainRoot` ships that SDK alone.
A worktree pinned to another SDK runs on the farm with no matching SDK, and the failing `dotnet` stands as a red tier.

### [MEDIUM] A project with no current restore goes to the farm and fails red

**Location:** internal/farmlisten/dependencies.go#worktreePackages
**Issue:** The packages a .NET run needs come only from packages.lock.json and obj/project.assets.json.
A fresh worktree that was never restored, or one whose assets file predates a project-file change, names none or old versions.
`missingDependencies` then reports nothing the farm lacks, and the run is sent.
Its implicit restore on the farm needs a package that is not in the global packages folder, and the run reaches no feed.
None of `farmRerunCause`'s branches (no verdict, a shortage, a runner crash, slice pressure) obviously covers a restore failure, so the red result stands.
The change description promises that "a package the hub's global packages folder lacks keeps the tier run on the hub", but that holds only for packages the walk saw.

### [MEDIUM] A held assertion is now conditional without a Loosened-Check trailer

**Location:** internal/farmserve/namespace_integration_linux_test.go#TestRunnerNamespacesAndMounts
**Issue:** At the review base, `disk=read-only` was asserted on every run.
The diff asserts it only when `writableDiskDir` returns a directory.
Commit 62277fbb2 explains why in prose, but no commit of the range carries the `Loosened-Check:` trailer the rubric requires.

### [MEDIUM] Robustness fixes outside the amended board entry

**Location:** internal/gaterun/child.go#newChildMarker
**Issue:** The marker token, the stripped inherited run marker, the ETXTBSY probe retry, `writableDiskDir` and `RestartListener` each fix a race that exists apart from the language seam.
The added entry licenses the protocol bump, the seam, the .NET provision, the NuGet cache, the run env and `farm: false`, and none of these five.
The token changes `LYM_GATE_CHILD_` markers for every local gate run.
Ruling on them is the parent's.

### [MEDIUM] The tied-child marker token has no test

**Location:** internal/gaterun/child.go#newChildMarker
**Issue:** Commit fb465c4fa fixes a sweep that killed the farm's commands process, which therefore broke before.
No test names `newChildMarker`, `childMarkerToken` or `LYM_GATE_CHILD`.

### [MEDIUM] The marker-last install order has no test

**Location:** internal/farmserve/dependencies_test.go#TestReceiveDependencies
**Issue:** `ANuGetPackageWithItsMarkerIsInstalledWhole` checks only the end state.
WalkDir visits `.nupkg.metadata` before `lib/`, so a regression that installs in walk order still passes every row.
A partial package would then count as held for every later run.

### [MEDIUM] Merge danger calls a protocol change two-way

**Location:** _lym/landing/summary.md:75
**Issue:** The diff bumps `ProtocolVersion` to 7 and renames the JSON keys of messages the lymfarm binary reads.
It also renames the runner flag `-go-dir` to `-toolchain-parent`.
The rubric makes a `two-way` call a finding when the diff changes a format another binary reads.

### [LOW] The blast radius leaves out the gate

**Location:** _lym/landing/summary.md:76
**Issue:** `farm` does not cover the marker change in internal/gaterun, which every local gate run sets and sweeps by.
Nor does it cover the vstest routing change in internal/gatecli.

### [LOW] One foreign or unreadable file keeps every tier local

**Location:** internal/farmlisten/dependencies.go#worktreePackages
**Issue:** Any WalkDir error, or a JSON decode failure of any lock or assets file, fails the whole read, a test fixture's included.
`farmDependencies` turns that into the cause that keeps every tier local.

### [LOW] Farm vstest counts do not reset between invocations

**Location:** internal/gatecli/farmroute.go#farmRoute
**Issue:** `runFarmAttempt` builds one counter (farmattempt.go:358) and never calls `startInvocation`.
The local path calls it in `runCommandStep` (tierrun.go:808-812).
A multi-invocation vstest tier on the farm can carry an open summary or failure block into the next invocation's lines.

### [LOW] Per-helper test of exactVersion

**Location:** internal/farmlisten/dependencies_test.go#TestExactVersion
**Issue:** The assets fixture of TestWorktreeDependencies already drives exactVersion with an exact and an open range.

### [LOW] Narrow test of farmLanguage

**Location:** internal/gatecli/farmroute_test.go#TestFarmLanguage
**Issue:** TestFarmDependencies drives the same path for Go only, and one scoper column folds the helper's cases into it.

### [LOW] lymfarm's doc and usage name the Go directory

**Location:** cmd/lymfarm/main.go:33
**Issue:** Lines 33-34, 46 and 137 describe the renamed argument, flag and test directory under their old names.

### [LOW] Run's doc names the Go directory

**Location:** internal/farmserve/serve.go:133
**Issue:** Lines 133-134 describe `prepareInstallDirs` and the staging sweep as acting on one Go directory.

### [LOW] gatecli's farm-run paragraph is Go-only

**Location:** internal/gatecli/doc.go:541
**Issue:** Lines 541-546 still describe modules, go.sum, the module cache and `go mod download` alone.

### [NIT] Two stale comments in gatecli

**Location:** internal/gatecli/farmattempt.go:85
**Issue:** These comments still say "go command" and "modules" where the code now handles any language's program and dependencies.

## Rejected

- code-tests finding 3, that the executable-mode row cannot catch the umask fix: the umask is process-global, so a row that set it could not run with `t.Parallel`, which PATTERN-test-speed requires. The row pins the installed mode, which is the behaviour callers rely on.
- code-scope finding 2, the hub side having no seam: kept as part of F1, which covers the same branches.
