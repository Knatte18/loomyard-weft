```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if the behaviour broke.

**Per behaviour, the test that pins it**

- Package-name rule `[a-z0-9][a-z0-9+.-]*`, including `-y` and `;` shapes: `TestProvisionBounds` name rows. Pinned.
- Install refuses a bad name before anything runs: `TestProvisionBounds/AnInstallRefusesAnotherNameBeforeItRunsAnything`. Pinned.
- Go version bound (`../`, `.incoming-*`, devel): `TestProvisionBounds` version rows. Pinned.
- `apt-get` update and install argv, `DEBIAN_FRONTEND`, both constants: `TestAptCommands`. Pinned.
- The install rule over Hello values (missing package, git and tmux floors, an unparsed line admitted, a fresh distro): `TestPackagesToInstall`. Pinned.
- Held-lock reader and cause reader over every `apt-get` recording: `TestAptReaders`. Pinned.
- dpkg status reader over its recording, and a missing file: `TestReadInstalledPackages`. Pinned.
- A held update retried every 5 s, the 300 s bound, and an install that finds the lock held: `TestInstallerWaitsOutAHeldLock`, all three rows. Pinned.
- An update failing for a cause other than a held lock fails at once: none.
- `ctx` cancelled during the retry wait: none.
- Install runs before the first grant: `TestProvisionInstallsAMissingPackageBeforeAnyGrant/TheInstallSucceeds`. Pinned.
- A failed install marks the farm down and the lease is refused: `.../AFailedInstallMarksTheFarmDown`. This passes through the listener's `newRelay` `Down` check, `farmlisten/relay.go:108-110`, not the farm's own refusal.
- The farm-side refusal of leases queued while a Provision is pending and then fails (`queueLease`, `c.down != ""`, `farmserve/connection.go`): none.
- The `queueLease` path for a run cancelled before the scheduler takes its request (`sched.cancel`): none.
- A Provision that does not decode, a second Provision ignored, a lost connection closing the Go spool: none.
- `sendsGo` exact-version rule: `farmlisten TestSendsGo`. Pinned.
- `writeGoRoot` resolves links (`src` a relative link outside the root, a file link): `TestWriteGoRoot/EveryLinkIsResolved`. Pinned.
- `writeGoRoot` refuses a link loop: `TestWriteGoRoot/ALinkBackToAnEnclosingDirectoryIsRefused`. Pinned.
- `writeGoRoot` with a dangling link: none.
- Go sent, kept as a directory under its version, staging removed, next run uses it, `RunRequest.GoVersion` stamped by the socket, spool ended by `FrameGoEnd`, runner `-go-dir` and commands-mode argument: `TestProvisionSendsTheCallersGoAndTheNextRunUsesIt`. Pinned.
- `unpackFiles` refusing a symlink in the Go stream: none.
- `openGoStream` refusing an invalid version on the wire, so the farm is marked down: none, though the `validGoVersion` predicate itself is pinned.
- `storeGo` keeping an existing version's distribution: none.
- `findGo` refusing a run whose version the Go directory lacks, and an invalid version: none. Only the older empty-version "no go binary" path has a test (`runner_integration_linux_test.go:535`).
- Hello `GoVersions` listing a kept distribution, and Hello `Packages` reporting dpkg-installed packages the caller named on an earlier connection (`rememberPackages`, `machine.state`): none. `TestRun` pins only the empty `GoVersions` and `Packages` case.
- `forgetToolLines` after an install: none.
- Listener's `ProvisionState` handling into the record (`Provisioned`, `Down`): the `provisioned()` waits in both tier1 tests. Pinned.
- `DownReason` for a down farm: `TestDownReason/AFailedInstall`. Pinned.
- Protocol 3, new frame types and JSON field names: `TestDecodePairing` rows and the updated protocol rows. Pinned.
- `gate.farm.packages` template default: `gateslot` `templateDefaults` and `gatecli TestRereadListenerConfig`. Pinned.
- `prepareInstallDirs` creating `goDir` 0o755: `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`. Pinned.
- `CallerGo`, which parses `go env GOVERSION GOROOT`, and its warning path in `gatecli`: none.
- Real `apt-get update` contract: `TestAptGetUpdateContract`. Pinned.
- Real `apt-get -s install` contract against a package the sources lack, which the acceptance criteria ask for: none.
- dpkg reader contract on the host: `TestReadInstalledPackagesContract`. Its doc comment claims something the recording does not bear out; see finding 9.
- Loosened checks: none. The changes to the protocol 2→3 rows, the `!=`→`DeepEqual` comparisons and the rootprep `goDir` assertion keep or tighten each check.

**Findings**

1. MEDIUM, design. Location: `internal/farmserve/apt_integration_linux_test.go`, where `TestAptGetUpdateContract` sits alone.
   - Summary: the acceptance criterion's tier1 contract for the real `apt-get -s install` of a package the sources lack has no test.
   - Evidence: decision-record.md Acceptance criteria, Stand-ins bullet 3. `_lym/landing/summary.md`, "No `apt-get -s install` contract", admits the omission.
2. MEDIUM, design. Location: `internal/farmserve/unpack.go`, `unpackFiles` (diff 006, lines 12-28).
   - Summary: no test sends a Go stream with a symlink entry and asserts it is refused.
   - This is the D8 bound against a link-target escape; `writeGoRoot` never emits links, so nothing exercises the guard.
   - Evidence: grep for `unpackFiles` found no test.
3. MEDIUM, design. Location: `internal/farmserve/runner.go`, `findGo` (diff 005, lines 791-812).
   - Summary: no row pins the refusal of a run whose Go version the farm lacks, nor of an invalid version, with its way forward.
   - Evidence: the only refusal test is the old empty-version path, `runner_integration_linux_test.go:535`.
4. MEDIUM, design. Location: `internal/farmserve/connection.go`, `queueLease` and `requestLease` (diff 004, lines 411-458).
   - Summary: no test pins the farm's own behaviour of holding a lease that arrives before the Provision ends and then refusing it with the cause on failure.
   - The tier1 failure row waits for `provisioned()` first, so the listener's `newRelay` `Down` check answers instead.
   - Evidence: `apt_integration_linux_test.go:213-221` in diff 004, and `farmlisten/relay.go:108-110`.
5. LOW, design. Location: `internal/farmserve/provision.go`, `machine.state` and `dialer.rememberPackages` (diff 005, lines 297-314; diff 004, dial.go hunk).
   - Summary: no test shows a Hello listing a kept Go version, or reporting the caller's packages installed on reconnect.
   - `TestRun` pins only the empty slices (`serve_test.go` hunk in diff 005, lines 958-961).
6. LOW, design. Location: `internal/farmserve/provision.go`, `installer.update` (diff 005, lines 202-222).
   - Summary: no row for an update that fails without a held lock, which must fail at once, nor for a context cancelled during the 5 s wait.
   - Evidence: `TestInstallerWaitsOutAHeldLock` rows, diff 004 lines 143-148.
7. LOW, design. Location: `internal/farmserve/provision.go`, `storeGo` and `openGoStream` (diff 005, lines 386-433).
   - Summary: no test covers an invalid version arriving on the wire and marking the farm down, nor an already-kept version being preserved.
8. LOW, design. Location: `internal/farmserve/connection.go`, `beginProvision` (diff 004, lines 357-393).
   - Summary: no test covers an undecodable Provision, a second Provision being ignored, or a lost connection closing the Go spool.
9. LOW, consistency. Location: `internal/farmserve/provision_integration_linux_test.go`, doc comment of `TestReadInstalledPackagesContract` (diff 005, lines 545-546).
   - Summary: the comment says the test finds dpkg "where the recording has them", but `neve-status` holds no dpkg stanza.
   - Evidence: diff 012, the recording holds gcc, git, linux-image and tmux only.
10. NIT, design. Location: `internal/farmlisten/provision.go`, `CallerGo` (diff 003, lines 290-303).
    - Summary: no test for the parse of `go env GOVERSION GOROOT` output, including the not-two-lines error.

Tool calls:
1. Grep of test files for `unpackFiles`, `go-dir`/`GoDir`, `findGo` refusal texts, `FrameGoEnd` and decode refusals: my context had the diff's tests but no search of the existing tests for coverage of these behaviours.
2. Grep for the "no go binary" and `ParseRunnerArgs` tests in farmserve and for config-key classification tests: to tell whether an existing test already covers the runner refusal and the key classification.
