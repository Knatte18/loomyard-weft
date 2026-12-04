---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmrun_integration_linux_test.go#TestFarmListenerLifeCycle
    summary: The board entry asks to show the change with a call that sends two shared_build tiers to the farm and builds once; the only demonstration is two direct runFarmAttempt calls of one tier with a hard-coded key, so execution.farmBuild's call-id key is driven by no test.
    fix: "Add a step to the farmRig flow that TestFarmListenerLifeCycle drives with real `lym gate test` calls (r.declareTier, r.mustGate), placed where the rig's farm takes runs: declare a gate.build whose command prints a marker and writes a file into an ignored directory, declare two shared_build tiers whose commands need that file, run one call with --host farm over both tiers, and assert that the call's output holds the build's marker once and that the second tier's line names the reuse (`on the farm reused the build an earlier run of this call left there`). Unverified: at which point of the flow the rig's farm server is live and takes a shared_build tier; read farmrun_integration_linux_test.go before placing the step. Keep the existing TestRunFarmAttempt row, which pins the attempt-level log and record."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmattempt_integration_linux_test.go#TestRunFarmAttempt
    summary: No test pins that a failed first command keeps no build; if Attempt.FirstPassed ran after a failing build, the call's later farm runs would skip the build and test stale or partial output, which can pass wrongly.
    fix: "Extend the row `a later run of the call's build starts from the tree the first one kept` so its prepare first runs c.attempt once with a build that writes built/output and then exits 1 under a key of its own (for example `failed-call`), asserts that run failed, then runs c.attempt again under the same key with a passing build and asserts its output holds `the build ran` (the farm kept nothing from the failed build). Unverified: that the row still fails once the ExitCode check in gaterun.RunAttempt's FirstPassed condition is removed; check by removing it locally before keeping the assertion."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gatecli/doc.go#Bound
    summary: The docs say the farm builds once per call, but the store is per farm machine and the kept build is reused by later tiers although it was built under the first tier's env, for each variable that tier's env sets and the call lacks, and under another run directory's tree path.
    fix: "In internal/gatecli/doc.go, beside the paragraph that opens `A shared_build tier run sent to the farm runs the build there as its first command`, add a Bound line: each farm machine keeps its own builds, so a call whose tiers go to two farm machines builds once on each; and a later run starts from a build made with the first such run's tier env, for each variable that env sets and the call lacks, and laid out under another run directory, so output that records the tree's absolute path names the first run's path. Say the same once in docs/dotnet-hub.md beside `The farm keeps the tree as a passing build left it`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runsession.go#keepBuild
    summary: keepBuild checks the run's build entry with os.Stat, which follows a symlink, so a build entry the run user replaced with a symlink or a file is moved into the store, and every later run of the key fails its lay-out, builds, and cannot keep a build again.
    fix: "In runSession.keepBuild, replace os.Stat with os.Lstat and return unless the entry is a directory (info.IsDir()), logging at debug that a non-directory build entry was left out. Update its doc comment to say only a directory is kept."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/buildstore.go#layOut
    summary: When copying a kept build fails and emptying the tree fails too, layOut returns with the tree partly filled, and layOutTree logs and unpacks the sent tree over the leftover kept files, so the run builds and tests a mixed tree.
    fix: "In buildStore.layOut, on a copy failure log the copy error with logger.Warn and return (false, nil) when emptyDir(dir) succeeds, and return (false, error) only when emptyDir fails. In runSession.layOutTree, return that error (`return false, fmt.Errorf(\"lay out the kept build: %w\", err)`) instead of logging it, so the run ends before its runner. Update layOut's doc comment to match."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:144
    summary: docs/gate-farm.md still says a shared_build tier's farm run runs the hub's build there first, and its What a run sends section names only the tree stores as RAM-root state under the cache bound, not the kept builds.
    fix: "At docs/gate-farm.md:144, say the call's first shared_build run on the farm runs the hub's build there first and the farm keeps the tree it left, so the call's later runs there skip the build. At docs/gate-farm.md:122, after `The stores count toward the farm's cache bound, and a trim removes a hub's store whole.`, add that a kept build counts toward the same bound and a trim removes it whole."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/farmlisten/socket_test.go:64
    summary: The assertion checks for protocol 9, but its failure message still says protocols 1 and 8.
    fix: "In internal/farmlisten/socket_test.go:64, change `want a refusal naming protocols 1 and 8` to `want a refusal naming protocols 1 and 9`."
---

### [MEDIUM] The call-level demonstration the entry asks for is missing

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#TestFarmListenerLifeCycle`
**Issue:** The entry's second goal point asks for a call that sends two `shared_build` tiers to the farm and builds once.
The new row in `TestRunFarmAttempt` calls `runFarmAttempt` twice on tier6 with the literal key `kept-call`, so the call's tier loop and `execution.farmBuild` (`internal/gatecli/farmroute.go:364-368`), which hands `e.callID` to each farm run, are never driven.
A `farmBuild` that sent an empty or per-tier key would fail no test.

### [MEDIUM] A failed build keeping nothing has no test

**Location:** `internal/gatecli/farmattempt_integration_linux_test.go#TestRunFarmAttempt`
**Issue:** `gaterun.RunAttempt` calls `FirstPassed` only after the first command exited 0 with no stop and time left (`internal/gaterun/attempt.go`, the new `i == 0` condition).
No test reaches a failing build with a build key, and the gaterun package has no test naming `FirstPassed`.
A break here keeps a failed build's tree, and later runs of the call skip the build and test that tree.

### [LOW] "Once per call" claims more than the key covers

**Location:** `internal/gatecli/doc.go#Bound`
**Issue:** The build store is per farm server (`newBuildStore(root.dir, pairing.Hub)` in `dial.go`), so a call whose tiers go to two farm machines builds on each.
The farm build's env takes the call's value of each variable the tier's env sets and the tier's value where the call lacks it (`farmRunRequest`), so the build differs between tiers, and the key is the call id alone.
Each run lays its tree out under a new run directory (`ramRoot.newRun`), so a reused build was made under another absolute path.
The docs say once per call without naming these bounds; the change description's to-check list names only the .NET `bin`/`obj` case.

### [LOW] A non-directory build entry is kept

**Location:** `internal/farmserve/runsession.go#keepBuild`
**Issue:** The run user owns the run directory and can replace `build` after the copy; `os.Stat` follows a symlink and `buildStore.keep` renames whatever is there.
`copyTree` then fails at the root on every later run, since `fslink.CreateFileLink` and `O_EXCL` refuse the existing `tree`, so nothing is written through the entry, but the key never reuses a build again.

### [LOW] A failed empty after a failed copy falls back onto a dirty tree

**Location:** `internal/farmserve/buildstore.go#layOut`
**Issue:** `layOut` joins the copy error with `emptyDir`'s, and `layOutTree` logs any error as "the run builds again" and unpacks over `dir`, which its contract says is empty and which may still hold kept files.

### [LOW] The farm doc still describes a build in every run

**Location:** `docs/gate-farm.md:144`
**Issue:** Lines 144-145 say a `shared_build` tier's farm run runs the hub's build there first, and line 122 names only the tree stores under the cache bound; the diff updated the same statements in `docs/dotnet-hub.md`, `docs/overview.md` and `internal/farmserve/doc.go`.

### [NIT] Stale protocol number in a failure message

**Location:** `internal/farmlisten/socket_test.go:64`
**Issue:** The condition on line 63 checks `protocol 9` while the message on line 64 names 8.
