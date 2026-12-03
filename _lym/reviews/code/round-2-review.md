---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: design
    location: internal/farmlisten/dependencies.go#WorktreeDependencies
    summary: "The code now picks each language's behaviour from tables keyed by language, but the Design decisions bullet of _lym/landing/summary.md still misstates what a further language takes. It omits the `farmwire.Languages()` list and a `Language` constant, which farmserve iterates and indexes into its `languages` map unchecked, so a new row missing there panics. It also calls the farm's map `language`, where the map is `languages`."
    fix: "In _lym/landing/summary.md, rewrite the Design decisions bullet that opens `Python fits the seam without a redesign` so it says that a new language adds a `Language` constant and its entry in `farmwire.Languages()` (internal/farmwire/dependency.go), and one row to each table keyed by `Language`: the farm's `languages` map (internal/farmserve/language.go), the hub's `hubLanguages` map (internal/farmlisten/language.go) and farmwire's `cacheLayouts` map. It also adds one entry to gatecli's `scoperLanguages` map. Keep the bullet's last sentence about what the rows hold. No code changes. The file is outside this round's changes list, so the carried location stays on the finding's original path."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/gaterun/child.go#newChildMarker
    summary: "Five robustness fixes still trace to no goal point and no Added after Discussion entry: the marker token, the commands process started without the inherited run marker, the ETXTBSY probe retry, writableDiskDir and RestartListener. The marker token also changes the marker of every local gate run. The record holds no added entry since round 1."
    fix: "Leave the code in place and defer this to the run's parent; the choice is the parent's, outside the fixer's write surface. Either rule the five fixes in scope, if the farm's own tests needed them to pass this task's gate, or split them into a task of their own and revert them here (commits fb465c4fa, 9e4cfc30d, 3931882cd, 62277fbb2 and 0b77d0fa0). Read in internal/testkit/farmkit/farmkit.go: RestartListener, which replaced StartListener in TestUpdate, retries a bind that fails with EADDRINUSE for up to a minute. No commit of the range carries a Loosened-Check trailer for that widened tolerance, so a ruling that keeps it also needs that trailer with a measured cause."
prior:
  - id: F1
    status: open
    answer: "The code part is fixed: hubLanguages in internal/farmlisten/language.go, cacheLayouts in internal/farmwire/dependency.go, scoperLanguages in internal/gatecli/farmroute.go and language.prebuilds() in internal/farmserve/runner.go. The summary correction the fix asked for is incomplete, so the finding is carried as F1 at LOW."
  - id: F2
    status: resolved
    answer: "CallerToolchain takes a dir. runFarmListen passes location.AnchorPath(), and runFarmAttempt stamps farmRequest.Toolchain from the worktree root. serveClient refuses a named version that differs from the provisioned one. That refusal arrives as a LeaseAnswer after the run start, which gateslot/farmlease.go:186 turns into a *FarmRefusal. runFarmAttempt's `case err != nil` then returns a fallback, so the tier runs on local slots."
  - id: F3
    status: resolved
    answer: worktreePackages collects every project file and refuses one with no lock file beside it and no obj/project.assets.json as new as itself, naming `dotnet restore`; TestWorktreeDependencies holds the never-restored row.
  - id: F4
    status: resolved
    answer: Commit 1f55d6924 carries the Loosened-Check trailer for TestRunnerNamespacesAndMounts with the measured cause.
  - id: F5
    status: open
    answer: Held by the parent, and the decision record lists no added entry since round 1; carried as F2.
  - id: F6
    status: resolved
    answer: "internal/gaterun/childmarker_test.go pins `^LYM_GATE_CHILD_<pid>_<token>_[0-9]+=1$` with a non-empty base32 token; a marker without the token fails it."
  - id: F7
    status: resolved
    answer: "The row ANuGetPackageWhoseOtherFilesFailToInstallIsNotMarkedWhole blocks `lib` with a file. `.nupkg.metadata` sorts before `lib` in the walk, so a receive that dropped the deferral would install the marker first and fail the wantAbsent check."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
    answer: TestExactVersion and its export are gone; the assets fixture carries the exact, open, differing, bare, comma-less and unbounded ranges.
  - id: F13
    status: resolved
    answer: TestFarmLanguage is gone; TestFarmDependencies has a scoper column and a dotnet row.
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

### [LOW] The change description's recipe for a further language omits `farmwire.Languages()`

**Location:** internal/farmlisten/dependencies.go#WorktreeDependencies (the site to change is _lym/landing/summary.md, Design decisions)

**Issue:** The language seam is now table-driven on both ends and in gatecli, which answers the focus directive's first question for the code.
The Design decisions bullet still says a new language adds one row to the farm's map, `hubLanguages`, `cacheLayouts` and `scoperLanguages`.
farmserve does not read its `languages` map's keys, though.
`languageCacheDirNames`, `ramRoot.cacheItems` in trim.go and `toolchainVersions` iterate `farmwire.Languages()` and index `languages[name]` with no presence check.
A language that has a constant and map rows but no entry in that list is never trimmed, swept or reported in a Hello.
A list entry with no farm row panics on a nil interface.
The bullet therefore understates what adding Python takes.
The bullet also names the farm's map `language`, where the map is `languages`.

### [MEDIUM] Robustness fixes outside the board entry still await the parent's ruling

**Location:** internal/gaterun/child.go#newChildMarker

**Issue:** The round-1 finding was held by the parent, and the decision record has no added entry since then, so it stays open.
The marker token changes the marker every local gate run sets and sweeps, which reaches beyond the farm the board entry is about.
The test kit's RestartListener also widens TestUpdate's tolerance for a failed bind without a Loosened-Check trailer.
That bears on the same ruling, since it belongs to commit 0b77d0fa0 among the five.

## Rejected

- The `if name == farmwire.LanguageGo` in farmserve's `machine.state` fills Hello's frozen `go_versions` field, which by protocol names Go alone; it decides no language's behaviour, so it is not raised under PATTERN-code-conventions.
- Dependency walk (focus entry 4): `testdata` in skippedDirNames matches case-sensitively, so a .NET repository's conventional `TestData` fixtures are walked. An undecodable fixture lock file, or an unrestored fixture project, then keeps every tier on the hub. A permission-denied directory is skipped with its projects, so its packages are neither named nor checked. Both cases fall back to local slots or skip a directory a local build could not read either. Neither is BLOCKING, and this incremental round raises nothing below BLOCKING.
- Restore state (focus entry 3): a never-restored project, and one whose assets file is older than its project file with no lock file, make farmDependencies return a cause, and placeTier keeps the tier local with it. The check compares only the project file's time. An edit to an imported file such as Directory.Packages.props, after the last restore, still sends the run with the old package set. Observed and not raised, for the reason above.
- A .NET run on the farm sets no `NuGetAudit=false`. Where NuGet's vulnerability audit is on, the restore may warn NU1900 because the run reaches no feed, and a project that treats warnings as errors would fail there. This is unverified, since no real farm run was made, and it is not BLOCKING.
- Merge danger (focus entry 6): `one-way` and `gate` cover the protocol bump, the runner's `-toolchain-parent` flag, the marker every local gate run uses and the vstest routing.

## Focus departures

- Focus entries 3, 4 and 5 ("Restore state …", "Dependency walk …", "Tests: … every assertion widened or made conditional …"): each was driven to a verdict. The gaps found there are recorded under Rejected, or folded into the carried F2, rather than raised as new findings. This incremental round may raise a new finding only at BLOCKING on a changed hunk, and the rubric binds over the directive.
