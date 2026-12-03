---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/farm-dotnet-live-trial.md:8
    summary: The change fixes the study's dotnet fault, but the study's preamble outcome and its index entry still call it open, against PATTERN-research-preamble.
    fix: "In docs/research/farm-dotnet-live-trial.md, in the yaml preamble's outcome (lines 8-10), replace the last line 'a shared build on the farm and dotnet not starting on the farm are still open.' with two lines: 'dotnet not starting on the farm was traced to the farm server's umask 077, which left the kept toolchain closed to the run user, and the server now opens every kept toolchain to every user;' and 'a shared build on the farm and the timed farm runs are still open.' Keep status: open, the date, commit and by keys, and the report body unchanged. Make the same replacement in the farm-dotnet-live-trial entry's Outcome lines in docs/research/README.md (lines 241-243), so the index outcome matches the preamble word for word. Name no task slug in the new text."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmdotnet_integration_linux_test.go:154
    summary: The board entry asks for a tier2 test that runs a .NET tier through a farm server; the diff adds none, and no added entry drops the request.
    fix: "Two choices for the run's parent. (a) Accept the gap: the parent records an added entry dropping the tier2 farm test, on the ground the change description gives, that a test farm runs commands as the server's own uid, where owner bits suffice, so no farm test in the gate can show this fault; the new tier0 TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask and the tier1 TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary carry the fix's coverage. (b) Build what is missing: a tier2 test that starts a root-mode farm server with a separate run user and runs a .NET tier through it; unverified whether the gate host can run a root-mode farm in any tier, since every farm test read here uses the non-root mode. Leave the code in place either way."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go#openToEveryUser
    summary: The walk chmods a symlink entry, and os.Chmod follows it, so the root server changes a file outside the distribution, and a dangling link fails the whole walk.
    fix: "In openToEveryUser's WalkDir callback in internal/farmserve/provision.go, after the err check and before entry.Info(), return nil when entry.Type()&fs.ModeSymlink != 0, so a link is left as it is and its target is never touched. Add one line to the function's doc comment: a symlink is left alone, so no file outside dir changes. A sent distribution carries no symlink, since unpackFiles refuses one, so only a link placed by hand in a kept copy reaches this."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go:557
    summary: When opening a kept copy fails, storeToolchain returns the error, and provision's refusal then says the sent distribution could not be kept and the next connection sends it again, which never happens for a version the farm reports held.
    fix: "In storeToolchain's kept branch in internal/farmserve/provision.go, replace 'return openToEveryUser(target)' with: if openToEveryUser(target) returns nil, return nil; otherwise log a logger.Warn naming the kept directory and the error, saying the fresh distribution replaces it, and fall through to the existing os.RemoveAll(target) and os.Rename(dist, target), whose dist is already opened to every user. Update the doc comment's kept-copy sentence to say a kept copy that cannot be opened is replaced by the sent one."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/doc.go:163
    summary: The package doc gives a sent distribution's modes, but not that a root-mode start and a send of a version already kept open a distribution kept with closed modes.
    fix: "In internal/farmserve/doc.go, after the added line ending 'since a run's commands run as another user.' (line 163), add the sentence: 'A root-mode start, and a send of a version already kept, open a distribution kept with closed modes the same way.'"
---

### [BLOCKING] The study's preamble and index still call the dotnet fault open

**Location:** `docs/research/farm-dotnet-live-trial.md:8`, and `docs/research/README.md:241-243`

**Issue:** The study's fault "on the farm `dotnet` does not start" is the fault this change fixes.
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change, and the outcome on both still reads "dotnet not starting on the farm are still open".
The parent's added entry "Farm .NET timing moves to a follow-up note" says "no update of docs/research/farm-dotnet-live-trial.md here".
Its rationale concerns the timed figures, and the constraint wins where the two conflict, per the review's constraint rule.
The fix therefore touches the preamble outcome and the index outcome alone, leaving the body and the timing for the follow-up note.

### [MEDIUM] No tier2 farm test, and no recorded drop of it

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go:154`

**Issue:** The board entry's Idea asks for the fix "with a tier2 test that runs a .NET tier through a farm server".
The diff adds a tier0 test and extends a tier1 test, and the change description says no new end-to-end test was added because a test farm runs commands as its own uid.
That reason looks sound, but the record's added entries drop only the timing, so the omission is the parent's to rule on.

### [LOW] The mode walk follows a symlink out of the distribution

**Location:** `internal/farmserve/provision.go#openToEveryUser`

**Issue:** `entry.Info()` returns the link's own mode, 0777, so the walk picks 0755 and `os.Chmod` changes the link's target, as root, wherever it lies.
A dangling link makes the walk fail.
Only a link placed by hand reaches it, since `unpackFiles` refuses symlinks in a sent stream.

### [LOW] A kept copy that cannot be opened gets a refusal with a dead way forward

**Location:** `internal/farmserve/provision.go:557`

**Issue:** The error reaches `provision` (`provision.go:441-444`), which blames the sent distribution and promises a resend.
`toolchainVersions` still lists the version, so the hub sends nothing and the next run meets the half-closed copy.
The fresh distribution, already opened, is discarded in the same call.

### [LOW] The package doc omits the repair of a closed kept copy

**Location:** `internal/farmserve/doc.go:163`

**Issue:** The toolchain paragraph states the modes of a sent distribution only.
The repair at a root-mode start (`serve.go:447-452`) and on a send of a kept version (`provision.go:556-557`) is new package behaviour the doc does not name.

## Rejected

- The code-tests lens raised no finding; I checked its reasoning that each repair path has a test that fails without it, and that the umask test's lack of `t.Parallel` is safe because Go releases paused top-level parallel tests only after every sequential test has finished.
- Handler check: the change description's claim that the toolchain is the one tree the server writes for the run user without setting modes or ownership holds. The dependency cache sets modes explicitly in `installFile`, and the run directory and the shared directories are handed over by `own` and `ownSharedDirs`.
- Handler check: the `two-way` door and the `farm` blast radius fit the diff, which changes only modes the server sets on its own toolchain files, with no record format, config meaning, deletion or outward push.
