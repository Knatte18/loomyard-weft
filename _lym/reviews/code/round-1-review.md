---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: "lymnet/farmcaller/provision.go:111"
    summary: "The listener's polling toolchain read now logs a start and an end line at Info for every program, where the base logged one line at Debug"
    fix: "Restore the quiet path for polling reads. In lymnet/spawn, add a second log function (handed in by a setter beside SetLog) and a variant of Output that logs through it; in lymnet/farmcaller, restore ProbeContext and have runToolchain take that variant under a marked context; in internal/gatecli/farm.go, hand farmcaller.ProbeContext(ctx) to the anchor recheck in runFarmListen's loop, as the base handed farmlisten.ProbeContext(ctx); wire the new setter to logger.Debug in cmd/lym/main.go and to the debug handler in lymnet/testkit/farmstart/role.go. Add the variant's name to bannedTokens in cmd/lym/tierpurity_test.go beside spawn.Output."
    origin: "lens:code-correctness"
  - id: F2
    severity: LOW
    class: design
    location: "lymnet/farmlisten/lease.go:24"
    summary: "The lease client's error texts lost the space after the prefix colon, so a refusal reads farmlisten:the farm lease was refused"
    fix: "In lymnet/farmlisten/lease.go, write farmlisten: followed by a space in the FarmRefusal Error method and in every fmt.Errorf prefix of the file (dial, send request, read answer, answer kind, write output, send run request, end tree). A grep of the test files for the glued spelling found no assertion on it."
    origin: "lens:code-correctness"
  - id: F3
    severity: LOW
    class: design
    location: "internal/lymcwd/enforcement_test.go:682"
    summary: "The fabric-vocabulary guard no longer scans the production Go files that moved from internal/ into lymnet/"
    fix: "In fabricVocabularyFailures, put the network module's directory (scankit.NetworkModuleDir) in the .go scope as internal/ is: add it to bareScope, and to hostScope for non-test files. Name the module in the function's doc comment. A grep found no bare weft or warp token in the module's production Go files; whether a host phrase there fails the guard is unverified, so run the package's tests and reword any hit."
    origin: "lens:code-affected-set"
  - id: F4
    severity: LOW
    class: consistency
    location: "cmd/lym/farmroute_enforcement_test.go:35"
    summary: "The route guard still gives holds the run's lease as the reason internal/gateslot may import farmwire, though the lease client moved to lymnet/farmlisten"
    fix: "Change the Why of the internal/gateslot/ entry to what the package does with the protocol now, as pattern/PATTERN-gate-farm.md words it: it weighs the farm's queue reports for the hub's slots (it also names the variables a farm run sets)."
    origin: handler
  - id: F5
    severity: LOW
    class: consistency
    location: "cmd/lym/farmroute_enforcement_test.go:32"
    summary: "Three guard allowances are widened with no Loosened-Check trailer, and the one trailer for TestFarmRunRoute names only farmcaller"
    fix: "Change no code for this. On a commit of this round's fixes, add one trailer per check: Loosened-Check: TestFarmRunRoute, saying lymnet/farmjob, lymnet/farmlang and lymnet/testkit/farmstart are admitted too, each importing lymnet/farmwire; Loosened-Check: TestEnforcement_TestkitInvariant, saying lymnet/testkit/farmstart may import os/exec and lymnet/spawn because it starts the test binary as the farm server; and a Loosened-Check for the guard that reads testOnlyCodeAllowed in cmd/lym/testonlycode_linux_test.go (take its test name from that file), saying farmlang.ToolchainKinds and farmlang.DependencyKinds are admitted because only tests call them."
    origin: handler
  - id: F6
    severity: LOW
    class: consistency
    location: "lymnet/farmserve/doc.go:1"
    summary: "The moved file header still names internal/farmserve"
    fix: "Replace internal/farmserve with farmserve in the header line of lymnet/farmserve/doc.go."
    origin: "lens:code-affected-set"
---

No finding blocks.
The job seam, the farm modes and the listener channels behave as before on the paths read, apart from the findings below.

This review read the seams, the listener changes, the guards, the starter and the PATTERN texts.
Moved files were judged from their rename diffs where opened, not line by line across the whole range.
No test was run.

### [LOW] Polling toolchain reads log at Info

**Location:** `lymnet/farmcaller/provision.go:111`, `internal/gatecli/farm.go` (anchor recheck)
**Issue:** `ProbeContext` and its Debug switch are gone.
`runToolchain` calls `spawn.Output`, which `cmd/lym/main.go` sends to `logger.Info`, so the long-lived listener logs every recheck's programs at Info.

### [LOW] Lease error prefixes are glued to their text

**Location:** `lymnet/farmlisten/lease.go:24`
**Issue:** The retarget from `gateslot: ` to `farmlisten:` dropped the space.
These errors reach the gate's output.

### [LOW] The vocabulary guard lost reach over the moved code

**Location:** `internal/lymcwd/enforcement_test.go:682`
**Issue:** The `.go` scope covers test files, `internal/`, the doc roots and, for host phrases, `cmd/`.
`lymnet/` is in none of them, so the moved server, listener, protocol and kit sources are unscanned.

### [LOW] Stale allow reason for gateslot

**Location:** `cmd/lym/farmroute_enforcement_test.go:35`
**Issue:** `gateslot` no longer holds a farm lease.

### [LOW] Widened allowances without trailers

**Location:** `cmd/lym/farmroute_enforcement_test.go:32`, `internal/testkit/enforcement_test.go`, `cmd/lym/testonlycode_linux_test.go`
**Issue:** The base `TestFarmRunRoute` admitted none of `farmjob`, `farmlang` or `farmstart`.
The testkit scan gained the starter's exemption, and the test-only guard gained two entries.
The plan asks for each, but the range's trailers name none of them.

### [LOW] Header names the old package path

**Location:** `lymnet/farmserve/doc.go:1`
**Issue:** The header says `internal/farmserve`.
