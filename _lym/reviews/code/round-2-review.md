---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "internal/farmwire/pairing.go declares TestToolchainsFlag; cmd/lymfarm/main.go serveOptions registers it through strings.TrimPrefix(farmwire.TestToolchainsFlag, \"-\"), and both gatecli startServer sites pass farmwire.TestToolchainsFlag. A grep finds no other literal of the flag in Go code, bar the flag's own line in the lymfarm doc comment."
  - id: F2
    status: open
    answer: No added entry in the decision record settles it, so it stays held for the parent and is carried.
  - id: F3
    status: resolved
    answer: "TestRun's AStoredPairingThatCannotBeDecodedLeavesTheOthersServed subtest now asserts that TryAcquireWriteLock on the live lock fails while Run serves and succeeds after Run returns. The lock is gofrs/flock, which conflicts across open file descriptions within one process, so the check fails if serveHeld stops holding the lock, releases it before serving or never releases it."
  - id: F4
    status: resolved
    answer: "TestStoreToolchainWaitsForAnotherServersKeepOnTheSameParent holds the store lock, waits for the unpack and then for a 200 ms grace, and asserts storeToolchain has not returned and the version is absent. A storeToolchain that skips the lock renames and returns within milliseconds of the unpack, so the poll loop or the grace catches it. A correct storeToolchain passes whatever the timing, since the grace only guards against a false pass."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/gatecli/farmrun_integration_linux_test.go#sharedFarmToolchains
    summary: The board entry asks the servers of one test binary to share one toolchain and build store; the diff shares the toolchain parent only, and no added entry narrows the goal, so each own-farm server still pays the cold build the entry names.
    fix: Leave the code as it is and defer this finding to the run's parent. The change description says a shared build store needs a server mode that mounts no tmpfs, which would run test servers unlike production ones. That design choice is the parent's ruling, not the fixer's. The two choices are to accept the narrowing and file the shared build store as a board note, or to build a shared build store as a new task.
---

### [MEDIUM] The build store is not shared, and no added entry narrows the goal

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#sharedFarmToolchains`

**Issue:** This carries round 1's F2 unchanged.
The board entry's Idea asks for one shared "toolchain and build store" made once per binary.
The diff shares the toolchain parent only.
Each server's build and module caches stay in its own RAM root, a tmpfs in its own mount namespace, so every own-farm server still pays the cold build.
The change description gives the reason, a server mode without a tmpfs that would make test servers run unlike production ones.
Only the parent can rule on that narrowing, and the decision record holds no added entry that does.

## Focus answers

- Flag name: the `-test-toolchains` name is one named constant, `farmwire.TestToolchainsFlag`.
  `serveOptions` and both gatecli integration-test start sites use it.
  The only other place the name appears is the flag's own line in the `cmd/lymfarm/main.go` doc comment, which documents the flag.
  No defect.
- Serving lock: yes.
  A `TestRun` subtest asserts that the live lock cannot be taken exclusive while `Run` serves, and that it can be taken once `Run` returns.
  `internal/lock` wraps gofrs/flock, whose locks conflict between two descriptors of one process, so both assertions work against a lock held in-process.
  Dropping the `defer holdToolchainParent(...)()` in `serveHeld`, releasing early or never releasing each breaks one of them.
  No defect.
- Store lock: yes.
  `TestStoreToolchainWaitsForAnotherServersKeepOnTheSameParent` holds `lymdirs.FarmToolchainStoreLockName`.
  It polls until the unpacked program exists under staging, then waits 200 ms and asserts that `storeToolchain` has not returned and the version directory is absent.
  Without the lock, `storeToolchain` would chmod one file, rename and return within milliseconds, so the test fails.
  The 200 ms wait cannot make a correct build flaky: with a correct `storeToolchain` the outcome does not depend on timing.
  No defect.

## Rejected

- The store lock is held during `openToEveryUser(target)` on an already kept version, so servers that share a parent take turns walking the whole kept tree.
  This may help explain the life-cycle test's 3.57 s → 16.70 s in the change description.
  No evidence shows it as the cause, and the description reports the slowdown honestly, so it raises no finding.
- `AcquireWriteLock` in `storeToolchain` takes no context, so a stuck holder blocks a provision.
  The holders only rename or chmod a local tree, and the in-process mutex it replaces had the same property.
- Merge danger `two-way` holds: the diff adds two lock files to the toolchain parent and changes no record, config meaning or outward push.
  An older binary ignores the lock files, and no reader of the toolchain directories lists the parent's own files.
