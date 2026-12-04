---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: "_lym/landing/summary.md#Design decisions"
    summary: The change description says an extra language's toolchain or dependency failure never refuses a farm run, but a farm-side failure to open or keep an extra distribution, or to install its libraries, takes the farm down for every run of the hub, and extra dependencies that push the lease request past one frame keep the whole run off the farm.
    fix: "In `_lym/landing/summary.md` `## Design decisions`, replace the bullet that opens \"Failures of an extra language's toolchain or dependencies never refuse a farm run.\" with text the code bears out: on this machine, a language whose toolchain is unknown and an extra language's dependencies that cannot be read or sent are left out with a warning, and the run goes ahead without them; on the farm, a failure to take or keep an extra toolchain's distribution, or to install the libraries its runtime loads, fails the Provision as a failure of the hub language's own toolchain does, so the farm takes no run of the hub until its next connection provisions it; and a lease request that the extra languages' dependencies push past one frame keeps the run on this machine. The evidence sites are `internal/farmserve/connection.go` `beginProvision` (the `openToolchainStream` error branch), `internal/farmserve/provision.go` `machine.provision` (the `storeToolchain` error branch and the `installer.install` error branch) and `internal/gatecli/farmchoice.go` `farmDependencies` (the `MaxFrameBytes` check after the extras loop). Change no code."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Verification"
    summary: The decision entry asks for up to two whole farm proof runs after the change is committed, but none was made; the description reasons about what such a run would have used instead of reporting one.
    fix: "With the change committed, run `lym gate test --host farm --tier tier1` and then `lym gate test --host farm --tier tier2`, one at a time in the foreground, and make no other farm call. In `## Verification` of `_lym/landing/summary.md`, replace the paragraph that opens \"No whole farm run of the tiers that hold the ten tests was made\" with what each call ran, the installed lym or this branch's build, and how many of the ten .NET fixture tests ran or skipped and with what skip reason. When the calls ran the installed lym, say so and count the in-tree tests listed above as the proof."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runsession_integration_linux_test.go#TestRunSession
    summary: No test pins that the dependency streams the caller writes, own language first and then each extra in order, are read by the farm in that order and kept in each stream's own language's cache; a drift would put NuGet files in the shared Go module cache or read the tree from the wrong offset.
    fix: "Add a case to `TestRunSession` (tier 1) whose request has `Toolchain.Language` go, a non-zero `DependencyBytes` stream of one Go module file, and one `ExtraDependencies` entry of language dotnet holding one NuGet package's files, followed by a one-file tree. Assert that the module file lies in the Go module cache's download directory, the package files lie in the NuGet folder under the RAM root, and the tree file lies in the laid-out tree. Add a second row where `DependencyBytes` is 0 and only the dotnet stream precedes the tree. Unverified: how the test's session helper builds a request with dependency streams and where its RAM root lies; I read only that `TestRunSession` exists at line 242 and requires tier 1."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/config.go#decodeConfig
    summary: A language repeated in `gate.farm.toolchains`, such as `[dotnet, dotnet]`, is not refused; the worktree's NuGet packages then travel twice in one dependency stream, the farm's `O_EXCL` unpack refuses the repeated entry, and every farm run of the hub ends with no verdict.
    fix: "In `decodeConfig`, refuse a `farm.toolchains` list that names a language twice, with an error naming the key in full through the repository's key-name helper and the repeated value, in the shape of the existing refusal of an unknown `gate.scoper` value. Add a row to `TestLoadConfig` with `farm: {toolchains: [dotnet, dotnet]}` and the exact error. Unverified: the exact site and wording of the scoper refusal; `config.go` names the scoper values at lines 156-181 but I did not read the check itself."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:146
    summary: "The doc says dependencies this machine's cache lacks are left out, implying only those, but when the cache lacks any package of an extra language the farm needs, `packageArchive` fails for the whole group and `runFarmAttempt` sends none of that language's dependencies."
    fix: "In `docs/gate-farm.md`, replace \"A language whose toolchain this machine lacks is left out, and so are dependencies this machine's cache lacks,\" with \"A language whose toolchain this machine lacks is left out, and when this machine's cache lacks any of a language's dependencies the farm needs, none of that language's is sent,\" keeping the next line unchanged."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go#farmDependencies
    summary: The frame-cap refusal names `len(dependencies)` as the hub language's dependencies, though the count now includes every extra language's.
    fix: "In `farmDependencies`, change the refusal's format string from \"the lease request naming the %d %s dependencies of the worktree takes %d bytes, over the farm's cap of %d bytes\" to \"the lease request naming the %d dependencies of the worktree takes %d bytes, over the farm's cap of %d bytes\" and drop the `language` argument."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1075
    summary: The overview's farm passage still says the listener provisions the farm only for the hub's language and names no way to give runs another language's toolchain.
    fix: "After the line ending \"with the libraries the .NET runtime loads for a .NET hub.\" in `docs/overview.md`, add a line: \"`gate.farm.toolchains` names languages besides the hub's own, such as `[dotnet]` for a Go hub whose tests run `dotnet`; the farm then also gets this machine's toolchain of each, with its libraries, and a run gets each on PATH and the dependencies the worktree's lock files name in it.\""
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Design decisions"
    summary: "The decision entry gives this hub `gate.farm.toolchains: [dotnet]`, but the change leaves the hub's config unset, so after the merge the ten tests still skip on the farm until someone sets it."
    fix: "Leave the code as it is. The setting is hub-wide config, which a task session cannot write: the hub orch or the operator applies `lym config gate --set farm.toolchains=[dotnet]` from the prime worktree once a lym of this change runs the hub's farm listener, or rules that it stays a step after the merge."
  - id: F9
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/dotnettestpackages/packages.lock.json
    summary: The lock file sits in `internal/gatecli/dotnettestpackages/`, not under `internal/gatecli/testdata` as the decision entry names, and no record entry approves the move.
    fix: "Leave the file where it is: `skippedDirNames` in `internal/farmlisten/dependencies.go` holds `testdata`, so a lock file there would never be read and the farm would get no package. The parent records the location or rules otherwise."
  - id: F10
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go#machine.provision
    summary: "The loop's `if stream.spool == nil { continue }` branch skips removing that stream's staging directory, against the doc's \"Each stream's staging directory is removed before it returns\"; no production caller builds a nil spool."
    fix: "Delete the `if stream.spool == nil { continue }` branch in the loop of `machine.provision`, and delete \"; nil when none was opened\" from the `spool` field's comment of `toolchainStream`. In `internal/farmserve/update_test.go`, where the case at line 406 builds `[]toolchainStream{{staging: staging}}`, give it a spool, `newSpool(filepath.Join(staging, \"spool\"))`, and then delete the `stream.spool != nil` check in `discardToolchainStreams`. Unverified: whether any other test builds a `toolchainStream` without a spool."
---

### [MEDIUM] The change description says extra failures never refuse a farm run

**Location:** `_lym/landing/summary.md`, `## Design decisions`

**Issue:** The bullet "Failures of an extra language's toolchain or dependencies never refuse a farm run" holds only for the caller side.
On the farm, `beginProvision` fails the whole Provision when `openToolchainStream` refuses an extra toolchain.
`machine.provision` does the same when `storeToolchain` fails for one, or when installing the combined package list fails, which now includes `libunwind8` and `libicu-dev` for a Go hub.
The farm then takes no run of the hub, Go-only runs included.
In `farmDependencies`, extra dependencies that push the lease request past `MaxFrameBytes` keep the whole run on this machine.
The code's behaviour matches what it already does for the hub's own toolchain and is defensible, but the description promises otherwise.

### [MEDIUM] No proof run was made

**Location:** `_lym/landing/summary.md`, `## Verification`

**Issue:** The added entry asks for up to two whole farm runs after the change is committed.
Only if those calls run the installed lym does it let the in-tree tests count as the proof.
The description says no run was made, because such a run would use the installed lym; it reports a prediction instead of a run.

### [MEDIUM] No test pins the order of dependency streams across caller and farm

**Location:** `internal/farmserve/runsession_integration_linux_test.go#TestRunSession`

**Issue:** `runFarmAttempt` writes its own language's archive and then each extra archive.
`layOutTree` reads the run language's stream and then each `ExtraDependencies` stream into that stream's language's cache.
A mismatch in order or lengths puts files into the wrong shared cache or misreads the tree, which corrupts state every later run shares.
`TestRunSession` and the farmattempt integration test drive Go-only requests with no extra stream.

### [LOW] A repeated language in farm.toolchains ends every farm run with no verdict

**Location:** `internal/gateslot/config.go#decodeConfig`

**Issue:** `farmDependencies` appends a language's dependencies once per time the language is named.
`splitMissingDependencies` groups the repeats into one group, so the archive lists every package file twice.
`writeEntry` in `internal/farmserve/unpack.go` opens with `O_EXCL`, so the repeated entry fails `layOutTree`.
`farmExtraToolchains` also sends the distribution twice.

### [LOW] The farm doc overstates what is sent when the cache lacks part of a language's dependencies

**Location:** `docs/gate-farm.md:146`

**Issue:** `packageArchive` returns `ErrPackagesLacking` when any package is lacking, and `runFarmAttempt` then skips the whole language's group.
The doc reads as if only the lacking packages are left out.

### [LOW] The frame-cap refusal credits every dependency to the hub's language

**Location:** `internal/gatecli/farmchoice.go#farmDependencies`

**Issue:** `len(dependencies)` now counts the extra languages' dependencies too, yet the message prints it beside the hub's language.

### [LOW] The overview's farm passage omits the extra toolchains

**Location:** `docs/overview.md:1075`

**Issue:** The passage says the listener provisions the farm for the hub's language and names only `gate.farm.packages`.

### [LOW] This hub's farm.toolchains setting is left for later

**Location:** `_lym/landing/summary.md`, `## Design decisions`

**Issue:** The added entry names `[dotnet]` for this hub.
No gate config is tracked in the repository, and a task session cannot write hub-wide config, so the setting is the parent's to apply or defer.

### [LOW] The lock file sits outside the path the decision entry names

**Location:** `internal/gatecli/dotnettestpackages/packages.lock.json`

**Issue:** The entry names `internal/gatecli/testdata`.
The lock file walk skips `testdata`, so the move is what makes the entry's intent work, but no record entry carries it.

### [NIT] A nil-spool branch skips staging removal

**Location:** `internal/farmserve/provision.go#machine.provision`

**Issue:** Only a test builds a `toolchainStream` without a spool.
The branch contradicts the function's doc and exists for that test alone.

## Rejected

- code-tests finding 1, that no test pins the routing of several distribution streams: a misrouted stream fails `storeToolchain`'s program check, since the Go program is not where the .NET layout puts it and the reverse, so the Provision goes down loudly. Nothing is corrupted, so this is no critical behaviour under the rubric.
- code-tests finding 3, that no test pins the extra toolchain's run environment: a break makes the .NET tests skip with their reason named. It neither lands wrong code nor corrupts state, so a missing test here is no finding under the rubric.
- code-correctness F2's behavioural half, that extra dependencies over the frame cap keep the run off the farm: kept as part of F1, as a false claim in the description. The message's wrong count is F6.

Focus entries settled:

- Multi-stream spooling on the farm: frames reach the right spool on every path.
  `receive` never waits, so the frame reader cannot block, and every spool and staging directory is released on an open failure, a store failure, an update restart and a lost connection.
  A second Provision is ignored by `provisionSeen`.
  The only gap is F10, which no production path reaches.
- `Dependency.Language` survives the lease request, `missingDependencies` and `splitMissingDependencies`.
  The written order and lengths match `layOutTree`, including an empty own-language stream: an empty archive writes no bytes and `layOutTree` skips a stream of 0 bytes.
- In `runner.go`, the Go and .NET run settings share no variable, .NET adds no GOFLAGS, and the hub's toolchain directory stays first on PATH.
  Cache directories and the RAM root cover every language through `languageCacheDirNames`.
- The lock file's second framework key is read by the one lock parser, which ranges over every framework.
  The cmd/lym C# fixture test builds with no package reference, so it needs only the SDK's packs, which travel with the distribution.
- Merge danger: the protocol bump is handled by the listener sending a farm of another build its own lymfarm, and an unknown `farm.toolchains` key only warns in an older build. `two-way` and `farm` hold.
