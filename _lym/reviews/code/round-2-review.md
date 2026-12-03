---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/gatecli/farmdotnet_integration_linux_test.go:154
    summary: "The board entry asks for a tier2 test that runs a .NET tier through a farm server, the parent ruled that request in scope, and the diff still adds none; the fixer left it out as held by the parent, which it is not."
    fix: "In internal/gatecli, add one tier2 test (tiergate.Require(t, 2), build tag and //lym:only marker as TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks at internal/gatecli/farmdotnet_integration_linux_test.go:154 uses) that runs the dotnet fixture's tier through a farm server started by newFarmRig while the farm process runs under the umask 077, and asserts the tier exits 0 with the fixture's tests passed. Reuse farmDotnetFixture, requireDotnetTestPackages, setGateKey and the gate helper pattern of that test; skip when dotnet is not on PATH as it does. Set the umask with syscall.Umask(0o077) before newFarmRig starts the farm and restore it in t.Cleanup, and leave the test out of t.Parallel with a comment saying the umask belongs to the process. Unverified: that a farm started by lymbin.StartFarm inherits the test process's umask (internal/testkit/lymbin/farm_linux.go was not read past its signature and uid map), and that the test fails on the code before this change: lymbin.StartFarm maps only the test's own uid into the farm's user namespace, so the test farm runs commands as the server's uid, where owner bits suffice and the pre-fix fault may not show. A root-mode farm with a separate run user, which would show it, is not available to any test read here."
prior:
  - id: F1
    status: resolved
    answer: "docs/research/farm-dotnet-live-trial.md's preamble outcome and the README entry's outcome now carry the same two lines, name the umask 077 cause and the fix, keep status open with the index entry opening with open, and name no tooling."
  - id: F2
    status: open
    answer: "Ruled in scope by the parent; the fixer report defers it as held, and the diff adds no tier2 test. Carried as F1 with class scope."
  - id: F3
    status: resolved
    answer: openToEveryUser returns nil for a symlink entry before entry.Info, and its doc comment says a symlink is left alone.
  - id: F4
    status: resolved
    answer: "storeToolchain's kept branch now warns and falls through to RemoveAll and Rename of the already-opened sent distribution when openToEveryUser(target) fails, and its doc comment says so."
  - id: F5
    status: resolved
    answer: "internal/farmserve/doc.go now says a root-mode start and a send of a version already kept open a distribution kept with closed modes the same way, matching prepareInstallDirs (called only when !opts.NonRoot at serve.go:233) and storeToolchain."
---

### [MEDIUM] No tier2 test runs a .NET tier through a farm server

**Location:** internal/gatecli/farmdotnet_integration_linux_test.go:154

**Issue:** The board entry's Idea asks for the fix "with a tier2 test that runs a .NET tier through a farm server".
No `Added after Discussion` entry drops that request, and the parent ruled round 1's F2 in scope as fixer work.
The round-1 fixer report lists F2 under Deferred as "decision-class and held by the parent", so no fix was tried.
The diff covers the mode repair with the tier0 `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` and the extended tier1 `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`, which drive the fix directly,
but neither is the tier2 farm run the entry asks for.
The change description's claim that no such test can show this fault holds for the farms the tests start, which run commands as the server's own uid;
that is a reason the parent weighed, not a record dropping the request.

## Focus answers

- Study outcome: the preamble's outcome and the index entry's Outcome are word for word the same.
  Both say the dotnet fault was traced to the farm server's umask 077 and that the server now opens every kept toolchain to every user,
  and both keep a shared build on the farm and the timed farm runs open.
  `status: open` stays, the index outcome opens with `open`, and the report body is untouched, as PATTERN-research-preamble asks.
  The new text names no tooling.
  The decision record's timing entry forbids updating the report with figures; the preamble change is the pattern's required update, not that work, so the two do not conflict.
- `openToEveryUser`: WalkDir calls the callback on a directory before reading it, so a 0700 directory is opened before its entries are listed.
  A symlink, dangling or not, and a root that is itself a symlink are skipped on the walk's own Lstat type, so no file outside the distribution changes and no dangling link fails the walk.
  A sent distribution holds only regular files and directories, since the unpack refuses the rest.
  The doc comment matches.
- Kept-copy branch: a kept copy that opens is kept and the sent one discarded with staging.
  One that fails to open is warned about and replaced by the sent copy, already opened.
  A failure in RemoveAll or Rename reaches provision's refusal, whose "the next connection sends it again" holds whenever the kept program is gone.
  It fails only when RemoveAll stops with the kept program still in place, which needs a second failure after a failed chmod on a root-run server; I raise no finding on that narrow case.
- `doc.go`: the paragraph matches the modes `openToEveryUser` sets and both repairs, the root-mode start (`prepareInstallDirs`, called only when `!opts.NonRoot`) and the send of a version already kept.
- Tier2 request: no added entry settles it; carried as F1 above.

## Rejected

- `_lym/landing/summary.md` says "the trial report is left unchanged", while the diff now changes its preamble.
  The file is not in this round's changes and the gap is not BLOCKING, so the incremental rule bars a new finding;
  the writer should reword it when the summary is next touched.
- `doc.go` does not name the replacement of a kept copy that cannot be opened; the package doc need not carry that detail, and the function's own doc comment does.
- `lym gate test ./internal/farmserve` passed in tier0 on this tree: 157 passed, 0 failed, 25 skipped.
