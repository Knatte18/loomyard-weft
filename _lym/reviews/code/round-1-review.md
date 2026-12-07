---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/farmlisten/testdata/npmlock/README.md:1
    summary: The recorded package-lock.json has no contract test against real npm and no sources file of the repository's form, as PATTERN-test-stand-ins and the record's Constraints require
    fix: "Follow the model in internal/gatecli/junit_integration_test.go. (1) Replace internal/farmlisten/testdata/npmlock/README.md with internal/farmlisten/testdata/npmlock/sources.txt. Give it one line per recording in the junit sources.txt form, `<file> | <command> | <date> | <tool versions>`, for example `vitest-workspace.package-lock.json | npm install --package-lock-only --ignore-scripts --no-audit --no-fund | 2026-12-07 | npm 10.9.9, Node v22.23.5`. (2) Commit the project the lock was recorded from as a fixture suite, for example internal/farmlisten/testdata/npmlock/vitest-workspace/ holding the root package.json (workspaces packages/*, lodash 4.17.21, devDependency vitest 5.1.2) and packages/halve/package.json (lodash 3.10.1). (3) Add a tier1 contract test, with tiergate.Require(t, 1), in a new internal/farmlisten/npmlock_integration_test.go of package farmlisten_test. It skips when node or npm is not on PATH. It copies the fixture suite into t.TempDir() and runs `npm install --package-lock-only --offline --ignore-scripts --no-audit --no-fund` there, skipping when npm's local cache cannot answer. It then compares farmlisten.NPMLockTarballs(fresh, arch) with farmlisten.NPMLockTarballs(the recording's root, arch) for x64 and arm64. Behind a -record-npm-lock flag it rewrites the recording and its sources.txt line instead. NPMLockTarballs is already exported to farmlisten_test through export_test.go. Unverified: that an offline `npm install --package-lock-only` succeeds from npm's local cache alone, which needs the packuments cached. TestVitestJUnitContract relies on the same cache for its offline install, but I did not run either."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/farmlisten/npmlock_test.go#TestNPMLockTarballs
    summary: D13's acceptance criterion asks the tier0 test to select the farm platform's esbuild and rollup entries, and the recording holds neither, so the test pins rolldown and lightningcss instead
    fix: "Choose one. (a) Accept the substitution: vitest 5.1.2 reaches its platform binaries through @rolldown/binding-* and lightningcss-*, which test the same selection rule. The change description's Design decisions already says so, and the run's parent rules it. (b) Keep the criterion as written: re-record the lock from a project whose vitest version reaches esbuild and rollup (vitest 3.x does), with the sources line and fixture suite of F1. Then change the include and exclude rows of AnX64FarmTakesTheLinuxX64PackagesAndTheWorkspacesNestedDependency and AnArm64FarmTakesTheLinuxArm64Packages to @esbuild/linux-x64, @rollup/rollup-linux-x64-gnu and their arm64 and foreign-platform peers, with the count the new recording gives. Re-recording needs registry access, which I did not verify the fixer has."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/dependencies.go:108
    summary: A fetched tarball whose SHA-512 is not the lock's fails with an error naming only the 124-hex tail of its content path, not the lock entry, since fetchFile returns writeWhole's error unwrapped
    fix: "In fetchFile, internal/farmlisten/dependencies.go, wrap writeWhole's error with the file's name and source. Replace `return writeWhole(target, response.Body, digest)` with `if err := writeWhole(target, response.Body, digest); err != nil { return fmt.Errorf(\"farmlisten: fetch %s from %s: %w\", what, source, err) }` followed by `return nil`. The wheel and tarball errors then name the wheel or the lock key, and TestNPMLockArchive's `has the SHA-512` row still matches through the wrapped text."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/npmlock.go#npmPlatformList.UnmarshalJSON
    summary: "An os, cpu or libc value of null parses as the list [\"\"], which admits no platform, so the entry is skipped silently and the farm's offline install lacks its tarball"
    fix: "At the top of npmPlatformList.UnmarshalJSON in internal/farmlisten/npmlock.go, add `if string(bytes.TrimSpace(data)) == \"null\" { *l = nil; return nil }`, with \"bytes\" imported. A null list then admits every platform, as an absent one does."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/npmlock.go#hubNodeArch
    summary: hubNodeArch returns Go's name for ppc64le, mipsle and mips64le, where Node's process.arch says ppc64, mipsel and mips64el, so a farm of those architectures skips every package whose cpu names its own
    fix: "Add cases to the switch in hubNodeArch, internal/farmlisten/npmlock.go: `case \"ppc64le\": return \"ppc64\"`, `case \"mipsle\": return \"mipsel\"`, `case \"mips64le\": return \"mips64el\"`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:431
    summary: "FarmDependencyRootName's doc says the kind's settings point a run at its directory, but npm-lock's settings return none and its run preparation points the run there"
    fix: "In internal/lymdirs/dirs.go, change the line `// The kind's settings point a run at that directory.` to `// The kind's settings, or its preparation of each run, point a run at that directory.`"
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/language.go:5
    summary: The file header lists what a dependency kind owns and leaves out the run preparation this diff adds to the seam
    fix: "In internal/farmserve/language.go, change line 5 to `// A dependency kind owns its dependency cache, the settings that point a run at it, any preparation of each run and the walk of its items.`"
---

### [BLOCKING] The recorded lock has no contract test and no sources file of the repository's form

**Location:** `internal/farmlisten/testdata/npmlock/README.md:1`

**Issue:** `PATTERN-test-stand-ins` says the code under test may read a recording of something outside the repository only when two things hold.
A contract test must drive the real thing and compare what lym reads from it with the recording (`pattern/PATTERN-test-stand-ins.md:63`).
The recording's source must be named beside it.
The record's Constraints apply this to `package-lock.json` fixtures: "recordings from real vitest and npm, named with their tool versions in a sources file, as `internal/gatecli/testdata/junit/sources.txt` does".
The diff adds the recording `vitest-workspace.package-lock.json` and describes it in a prose `README.md`, not a `sources.txt` line.
It adds no test that runs real npm over the recorded project and compares `readLockedTarballs`' selection with the recording's.
It also leaves out the project the lock was recorded from, so nobody can record it again.
`internal/gatecli/junit_integration_test.go` does all three for the vitest JUnit recordings in this same project.
`npmlock_integration_test.go` runs real npm, but over a lock it writes by hand, so it pins the farm's install, not the recording.

### [MEDIUM] D13's acceptance criterion names esbuild and rollup, and the test pins rolldown and lightningcss

**Location:** `internal/farmlisten/npmlock_test.go#TestNPMLockTarballs`

**Issue:** The D13 criterion asks the tier0 test to select "the farm platform's esbuild and rollup entries".
The recording holds no esbuild or rollup entry, because vitest 5.1.2 reaches `@rolldown/binding-*` and `lightningcss-*`.
The test pins those instead.
The change description gives the reason, but no added entry or ruling in the record accepts it.
Both packages test the same selection rule, so the criterion's intent likely holds.
Whether to accept the substitution or re-record is the parent's call.

### [LOW] A digest mismatch names the content path's hex tail, not the lock entry

**Location:** `internal/farmlisten/dependencies.go:108`

**Issue:** `writeWhole` names the file by `filepath.Base(target)`.
For a wheel that base was the wheel's file name; for a tarball it is the 124-hex tail of `_cacache/content-v2/sha512/..`.
`fetchFile` returns that error unwrapped, so its `what` ("the tarball of <key>") never reaches it.
The gate's local-cause line for a tampered or mis-locked tarball then names nothing a person can act on.

### [LOW] A null platform list skips the entry silently

**Location:** `internal/farmlisten/npmlock.go#npmPlatformList.UnmarshalJSON`

**Issue:** `json.Unmarshal` of `null` into a string succeeds and leaves it empty, so the list becomes `[""]`.
`allows` then admits nothing, and the entry is left out of the tarballs.
The farm's offline install fails on the missing tarball instead of the run staying local with a cause.
npm does not normally write null here, hence LOW.

### [LOW] hubNodeArch misnames three little-endian architectures

**Location:** `internal/farmlisten/npmlock.go#hubNodeArch`

**Issue:** Node names `ppc64le` as `ppc64`, `mipsle` as `mipsel` and `mips64le` as `mips64el`, and the function returns Go's names for them.
D13 names only `amd64` and `arm64`, hence LOW.

### [LOW] FarmDependencyRootName's doc says only settings point a run at a kind's directory

**Location:** `internal/lymdirs/dirs.go:431`

**Issue:** The npm-lock kind's `settings` return none, and its `prepareRun` points the run at the directory through the run's own npm cache, so the sentence no longer holds for every kind.

### [NIT] language.go's header leaves out the run preparation

**Location:** `internal/farmserve/language.go:5`

**Issue:** The header lists what a dependency kind owns and stops short of the `runPreparer` seam the diff adds to the same file.

## Rejected

- The run-preparation call sits in `runner.go`, not `runsession.go` as the goal's Exports names it. `runRequest` is the only path to a run's commands, kept build tree included, and the run's temp directory is created there, so the goal's intent is built.
- The uv-lock refactor (`fetchFile`, `writeWhole`, `fileDigest`) changes no uv-lock behaviour. `uvlock.go` requires a `sha256:` hash on every wheel, and the wording of the status error is unchanged.
- Merge danger `two-way`/`farm`: the wire's shape is unchanged. An older farm refuses a TypeScript dependency stream, and the hub then runs the tier locally. A revert leaves only caches that a farm start sweeps, so the call holds.
