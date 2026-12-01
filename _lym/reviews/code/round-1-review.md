---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/provision.go#provision
    summary: "A GOROOT send that fails part-way still ends with FrameGoEnd. writeGoRoot returns before archive.Close, so the stream stops at a tar entry boundary. The farm's tar reader takes that as a clean end, so a partial distribution is kept as the caller's Go version."
    fix: "In `(*hub).provision` in internal/farmlisten/provision.go, when `writeGoRoot` returns an error, log it and call `held.conn.Close()` instead of sending `FrameGoEnd`, then return. The farm's connection context then ends, the `context.AfterFunc` in `beginProvision` closes the spool, `unpackFiles` fails with errSpoolClosed, and `storeGo` removes the staging directory without keeping anything. Send `FrameGoEnd` only after `writeGoRoot` returned nil. Add a test row to `TestWriteGoRoot`, or a farm-side tier1 row, with a dangling link placed after `bin/go` (for example `misc/dangling -> ../nowhere`), and assert that no `<Go dir>/<version>` directory is kept. Unverified: that the new row fails before the fix; it rests on archive/tar's Reader.Next returning io.EOF at a block boundary that has no end-of-archive blocks."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go#storeGo
    summary: "storeGo keeps whatever unpacked and never replaces a kept version. A version directory that lacks bin/go is left out of the Hello, so the listener sends the distribution again, but storeGo returns nil because the target exists. Every run is then refused with a way forward that never happens."
    fix: "In `storeGo` in internal/farmserve/provision.go, after `unpackFiles` succeeds, require `goBinaryOf(staging-relative dist)`, that is `filepath.Join(dist, \"bin\", \"go\")`, to be a regular file. Return an error naming the missing go binary when it is not. Under `goStoring`, treat a target whose `goBinaryOf(m.goDir, version)` is not a regular file as absent: `os.RemoveAll` it before the `os.Rename`. Keep the early return only for a target whose go binary is present. Add a tier1 or package-internal test that pre-creates `<goDir>/<version>` without `bin/go`, sends a whole distribution, and asserts that `bin/go` is kept afterwards."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/farmserve/apt_integration_linux_test.go#TestAptGetUpdateContract
    summary: "The tier1 contract test runs only the real apt-get update. The record's Constraints and Acceptance criteria also ask it to run the real apt-get -s install of a package the sources lack and compare that against its recording. No such recording exists, and the change description drops that half on the writer's own call."
    fix: "Leave the code in place and defer this finding to the run's parent. Its only sound change is a ruling, which lies outside the fixer's write surface. The parent either supplies a root recording of `apt-get -s install <package the sources lack>` on Septim, from which the fixer adds the comparison to this test, or rules this half out of scope. A correction the record lacks goes in as a board note for a new task. Never hand-write the answer."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/unpack.go#unpackFiles
    summary: "No test sends a Go stream that holds a symlink entry and checks that it is refused. That refusal is the D8 bound against a link escape out of the Go directory, and writeGoRoot never emits a link, so no existing test reaches the guard."
    fix: "Add a test in internal/farmserve that calls `unpackFiles` (exposed through export_test.go, or from an internal `_test.go` file in package farmserve) on a tar stream built with archive/tar. The stream holds a directory, then a `tar.TypeSymlink` entry `src -> ../../etc`. Assert that the error contains `a symlink, which this stream may not carry` and that no `src` path exists under the target directory."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner.go#findGo
    summary: "No test pins a run's refusal when the farm's Go directory lacks the requested Go version, or when the version is no Go release. Both are new behaviours with their own way forward. Only the older empty-version no-go-on-PATH path is covered."
    fix: "Add rows in internal/farmserve that run `findGo` (internal test, or exposed through export_test.go) over an empty temp Go directory. With `go1.99.0`, assert that the binary is empty and the refusal contains `the farm holds no Go go1.99.0` and `way forward`. With `devel go1.27-x`, assert that the refusal contains `is no Go release the farm keeps`. With a temp `<dir>/go1.99.0/bin/go` regular file, assert that that path is returned with no refusal."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/connection.go#queueLease
    summary: "No test pins the farm's own handling of a lease that arrives while a Provision is still running and that is refused with the cause once the Provision fails. The tier1 failure row first waits for the record to show the farm down, so the listener's newRelay check answers and queueLease's refusal is never reached."
    fix: "Add a row to `TestProvisionInstallsAMissingPackageBeforeAnyGrant` in internal/farmserve/apt_integration_linux_test.go, or a sibling test, that requests the lease before waiting on `provisioned`. Use a stand-in install answer of `held-install` and `held-update` updates, so the Provision takes the retry path and the lease waits. Assert that the lease answer is a refusal whose reason contains `the farm could not install jq`. Unverified: whether the listener's own `Down` check can still win the race. If it can, drive the farm side through farmwire directly in an internal test of `connection`."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: internal/farmserve/provision.go#provision
    summary: "After an install, the farm re-reads the git and tmux lines but never checks them against the floor again. When the distro's git or tmux is below lym's floor, apt-get install succeeds without raising it, and the farm reports ready although runs need the floor."
    fix: "In `(*machine).provision` in internal/farmserve/provision.go, after `m.forgetToolLines()`, read `git, tmux := m.toolLines()` and run `toolfloor.CheckGit(git)` and `toolfloor.CheckTmux(tmux)`. When either returns `parsed == true` with a non-nil error, return `nil` and a down cause naming the tool, its line and the floor error, with a way forward to upgrade it on the farm machine. Add a row through the `ToolLines` seam with a line below the floor both before and after the install."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/accept.go#serve
    summary: "The listener sends the Provision, and when the Hello has no go_versions the whole GOROOT, to a farm of another protocol version that newRelay refuses every run. That repeats on each reconnect of an old farm."
    fix: "In `(*hub).serve` in internal/farmlisten/accept.go, start `h.provision(held, hello)` only when `hello.Protocol == farmwire.ProtocolVersion`. Add a row to the farmlisten tests asserting that no FrameProvision is sent to a farm whose Hello names protocol 2."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go#run
    summary: "When the server context is cancelled, exec.CommandContext kills apt-get. run then treats the resulting ExitError (exit -1) as an answer, so the install reports apt-get exited -1 with an output line instead of the cancellation."
    fix: "In `(*installer).run` in internal/farmserve/provision.go, check `ctx.Err()` right after `cmd.Run()` and return `answer, ctx.Err()` when it is non-nil, before the `errors.As(err, &exited)` branch."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go#openGoStream
    summary: "A server killed while a Go distribution streams in leaves a .incoming-* staging directory in the Go directory, with the spooled tar and a partial unpack. No start removes it."
    fix: "In `Run` in internal/farmserve/serve.go, once the server lock is held and before the dial loops start, remove every entry of `opts.GoDir` matching `lymdirs.FarmGoIncomingPattern` with `filepath.Glob` and `os.RemoveAll`, and log each removal. Add a non-root test row that pre-creates `<goDir>/.incoming-x` and asserts it is gone once the server is up."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/connection.go#requestLease
    summary: "Leases that arrive before the Provision ends each wait in a goroutine of their own. Once the Provision ends, they race into queueLease, so leases of equal priority reach the scheduler in arbitrary order rather than arrival order."
    fix: "In internal/farmserve/connection.go, hold the requests that arrive before `c.provisioned` closes in an ordered slice on `connection`, guarded by `c.mu`. Have `finishProvision` drain that slice in order through `queueLease` after closing `c.provisioned`. Drop the per-lease waiting goroutine."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/provision.go#state
    summary: "No test shows a Hello that lists a kept Go version, or that reports the packages the caller named on an earlier connection as installed. TestRun pins only the empty slices."
    fix: "Add a row in internal/farmserve/serve_test.go, or a provision_test.go row, that runs a non-root server over an Options.GoDir holding `go1.99.0/bin/go` as a regular file and a DpkgStatus of `testdata/dpkg/neve-status`. After a first connection whose Provision names `gcc`, `jq`, assert that the next Hello has `GoVersions == [go1.99.0]` and `Packages == [gcc]`."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/apt_integration_linux_test.go#TestInstallerWaitsOutAHeldLock
    summary: "No row covers an update that fails for a cause other than a held lock, which must fail at once with no retry, or a context cancelled during the 5 s wait."
    fix: "In `TestInstallerWaitsOutAHeldLock` in internal/farmserve/apt_integration_linux_test.go, add a cancellation row: answer updates with `held-update`, give the installer an `after` that returns a channel which never fires, cancel the context once the first update has run, and assert that `install` returns an error wrapping `context.Canceled` after exactly one update run. The non-lock failure row needs a recorded update that fails for another cause. None of the recordings `update`, `held-update`, `held-install` and `install` is one, so that row waits for such a recording and is not hand-written."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/connection.go#beginProvision
    summary: "No test covers a Provision that does not decode, an invalid Go version on the wire that marks the farm down, a second Provision being ignored, or a kept version that storeGo keeps."
    fix: "Add internal rows in internal/farmserve that drive `connection.control` with a FrameProvision whose body is `{` and assert a ProvisionState frame whose Down contains `does not decode`. Add a row with `{\"go_version\":\"../x\",\"sends_go\":true}` and assert Down contains `takes no Go distribution`. Add a row that sends two Provisions and asserts that only one ProvisionState is sent."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:106
    summary: "The gate package doc's Config section describes gate.farm.enabled and gate.farm.listen but not the new guard key gate.farm.packages."
    fix: "After the `gate.farm.listen` lines in internal/gateslot/doc.go (around line 107), add: `gate.farm.packages` is a guard key naming the OS packages a tier run needs on the farm, `[gcc, git, tmux, jq]` in the template; the farm installs any it lacks before it grants a run."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:420
    summary: "The lym gate status contract lists every not-up reason without the new one for a farm that failed to provision. The lym gate farm listen paragraph does not say that the listener reads go env at start and provisions each held farm."
    fix: "In internal/gatecli/doc.go, extend line 420 to: Otherwise it is no live listener, no connected farm, a farm of another protocol version or a farm that takes no run of this hub, with the cause it gave. In the `lym gate farm listen` paragraph (lines 392-411), add one line saying the listener reads `go env GOVERSION GOROOT` once at start, and sends each held farm its Go distribution when the farm lacks that version and the packages of `gate.farm.packages`."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/farmserve/provision_integration_linux_test.go#TestReadInstalledPackagesContract
    summary: "The test's doc comment says it finds dpkg where the recording has it, but the neve-status recording holds no dpkg stanza."
    fix: "Reword the doc comment of `TestReadInstalledPackagesContract` to say that it finds git, which the recording holds as installed, and dpkg, which every host with a dpkg status holds. Drop the claim that the recording holds both."
  - id: F18
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/provision.go#CallerGo
    summary: "No test pins CallerGo's parse of the go env GOVERSION GOROOT output, or its refusal of output that is not two lines."
    fix: "Add a tier1 row in internal/farmlisten that calls `CallerGo(context.Background())` and asserts that the version matches `^go[0-9]` and that the root is an existing directory holding `bin/go`. The parse error path needs a go stand-in, which this boundary does not have; leave that path to review."
---

### [BLOCKING] A failed GOROOT send ends as a complete one

**Location:** internal/farmlisten/provision.go#provision

**Issue:** `writeGoRoot` returns at its first error: a dangling link, a link loop, or an unreadable or missing root. It never reaches `archive.Close`, so the stream stops at a 512-byte entry boundary or is empty. `provision` then logs the error and still sends `FrameGoEnd`. On the farm, `spool.receive` marks the spool complete. archive/tar's `Reader.Next` returns `io.EOF` at a block boundary that has no end-of-archive blocks, and `unpackStream` treats that as the end. `storeGo` then renames the partial tree into `<Go dir>/<version>`. The directories sort as `bin` before `src`, so a failure under `misc`, `pkg` or `src` leaves a kept version with `bin/go` and no standard library. The farm reports that version as held, so it is never sent again. Runs then use a broken GOROOT. D8 asks for the caller's exact Go distribution, kept by version.

### [MEDIUM] storeGo never replaces a kept version without a go binary

**Location:** internal/farmserve/provision.go#storeGo

**Issue:** When a partial stream (F1) or an empty one leaves `<Go dir>/<version>` without `bin/go`, `goVersions` leaves the version out of the Hello. The listener therefore sends the distribution again. `storeGo` sees that the target exists and returns nil, so the farm reports ready. Every run is then refused by `findGo` with "the farm's next connection to its caller sends it", which never comes true. Only a hand deletion on the farm recovers.

### [MEDIUM] The apt-get -s install half of the contract test is not built

**Location:** internal/farmserve/apt_integration_linux_test.go#TestAptGetUpdateContract

**Issue:** The record's Constraints apt-get bullet and its Acceptance criteria ask the same tier1 test to run the real `apt-get -s install` of a package the sources lack, and to compare its exit code and the package it names with that answer's recording. The diff runs only `apt-get update`. The change description says no such answer was recorded. The record's own recording list in Open risks names none either, so the writer cannot build the half without a recording or a ruling. The code stays in place, and the parent decides.

### [MEDIUM] The Go stream's symlink refusal is untested

**Location:** internal/farmserve/unpack.go#unpackFiles

**Issue:** `unpackFiles` refuses a `TypeSymlink` entry, which is what keeps a caller's distribution from planting a link out of the Go directory, as D8's bound requires. No test sends such an entry. `writeGoRoot` never emits one, so the tier1 send test cannot reach the guard either.

### [MEDIUM] findGo's new refusals are untested

**Location:** internal/farmserve/runner.go#findGo

**Issue:** A run that names a Go version the Go directory lacks, or one that is no Go release, is now refused with its own way forward. No row reaches either refusal. The only refusal test covers the older empty-version path.

### [MEDIUM] The farm-side refusal of a waiting lease is untested

**Location:** internal/farmserve/connection.go#queueLease

**Issue:** `AFailedInstallMarksTheFarmDown` waits until the listener's record shows the farm down before it asks for a lease. The listener's `newRelay` then refuses the lease from its own `Down` field, and the lease never reaches the farm. The farm's own path is unexercised: a lease held while the Provision runs, then refused with `c.down` once it fails.

### [LOW] No floor check after the install

**Location:** internal/farmserve/provision.go#provision

**Issue:** D8 installs git or tmux when its line fails `toolfloor.CheckGit` or `toolfloor.CheckTmux`. After the install, `provision` re-reads the tool lines but returns ready without checking them against the floor again. When the distro's own package is below the floor, the install leaves it there, and the farm reports ready although runs need that floor.

### [LOW] Provisioning a farm of another protocol

**Location:** internal/farmlisten/accept.go#serve

**Issue:** `serve` starts `provision` before any protocol check. A protocol-2 farm's Hello has no `go_versions`, so `sendsGo` is true, and the whole GOROOT streams on every reconnect to a farm that `newRelay` refuses every run.

### [LOW] Cancellation reported as an apt-get exit

**Location:** internal/farmserve/provision.go#run

**Issue:** When `serverCtx` is cancelled, `exec.CommandContext` kills apt-get. The resulting `*exec.ExitError` takes the answer branch, so the cause reads `apt-get update exited -1` with an output line, not the cancellation.

### [LOW] Staging directories outlive a killed server

**Location:** internal/farmserve/provision.go#openGoStream

**Issue:** Only `storeGo`'s defer removes a `.incoming-*` directory. A server killed mid-stream leaves the spooled tar and the partial unpack on disk under `/var/lib/lymfarm-go`, and no later start removes them.

### [LOW] Waiting leases lose their arrival order

**Location:** internal/farmserve/connection.go#requestLease

**Issue:** Each lease that arrives before the Provision ends gets a goroutine of its own. All of them wake when `c.provisioned` closes, so equal-priority requests reach the scheduler in arbitrary order rather than in the order they arrived.

### [LOW] The Hello's provisioning fields are pinned only empty

**Location:** internal/farmserve/provision.go#state

**Issue:** `TestRun` pins `GoVersions` and `Packages` as empty slices only. No test shows a kept version listed, or `rememberPackages` feeding the next Hello's installed packages.

### [LOW] The update's other failure paths are untested

**Location:** internal/farmserve/apt_integration_linux_test.go#TestInstallerWaitsOutAHeldLock

**Issue:** No row covers an update failure that names no held lock, which must end at once, or a cancellation during the retry wait. The first needs a recorded answer that does not exist yet.

### [LOW] beginProvision's refusals are untested

**Location:** internal/farmserve/connection.go#beginProvision

**Issue:** No test covers an undecodable Provision, a Go version on the wire that is no release, or a duplicate Provision. Each of these is a branch the diff adds that sends its own ProvisionState.

### [LOW] gateslot's package doc lacks the new key

**Location:** internal/gateslot/doc.go:106

**Issue:** The `# Config` section describes each farm key but not `gate.farm.packages`, its default, or that only the hub file sets it.

### [LOW] gatecli's doc misses the new down reason and provisioning

**Location:** internal/gatecli/doc.go:420

**Issue:** The `lym gate status` contract lists every reason a farm is not up and leaves out the new one for a farm that takes no run of this hub. The `lym gate farm listen` paragraph says nothing of the `go env` read or of provisioning.

### [LOW] The dpkg contract test's comment overstates the recording

**Location:** internal/farmserve/provision_integration_linux_test.go#TestReadInstalledPackagesContract

**Issue:** The comment says the test finds dpkg where the recording has it. `neve-status` holds gcc, git, a config-files kernel image and tmux, and no dpkg stanza.

### [NIT] CallerGo's parse is untested

**Location:** internal/farmlisten/provision.go#CallerGo

**Issue:** No test runs `CallerGo` against a real `go env`, or checks its two-line parse.

## Rejected

- The code-tests lens's MEDIUM design finding on the missing `apt-get -s install` contract duplicates F3. It is kept once, as the code-scope lens's `decision` finding, since only a recording or a parent ruling can settle it.
- Handler consideration, not raised: there is no size or entry limit on the Go stream. Only a caller that proved it holds the hub's token can send one, and D8 sets no bound beyond the Go directory and the version name.
