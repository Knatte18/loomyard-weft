---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    location: internal/farmserve/sandbox_linux.go:20
    carries: F11
    summary: "LimitCoreDumps still reports success when it leaves RLIMIT_CORE at 0. On EPERM with a hard limit below 1 it sets 0 as soft and hard and returns nil, so the server and a non-root runner start with a core limit of 0. The Goal and D11 ask for RLIMIT_CORE 1 for the server, the runner and its tree, and they allow no 0. No Pattern-Departure trailer covers it, and the record holds no added entry that rules on it."
    fix: "Two choices; the round-1 fixer deferred this to the run's parent and the record still carries no ruling. (a) Follow the Goal: in internal/farmserve/sandbox_linux.go LimitCoreDumps, drop the EPERM fallback so the Setrlimit error is returned. A non-root runner or server under a hard core limit of 0 then ends before any command. In internal/farmserve/runner_integration_linux_test.go and ramroot_integration_linux_test.go, every test that starts a runner or a server then checks syscall.Getrlimit(RLIMIT_CORE) first. When the hard limit is below 1 it calls t.Skip naming that prerequisite. Also remove the 'Bound: a non-root runner whose hard limit is already 0 keeps 0' sentence at internal/farmserve/doc.go:85 and the matching design-decision bullet in _lym/landing/summary.md. Unverified: whether a gate shell with a hard limit above 0 exists anywhere these tier1 tests run; in this round's run the gate's hard limit was 0, so (a) would leave every runner and server test skipped there. (b) Keep the fallback, scoped to the test-only non-root mode, under a parent ruling the record does not yet hold. The fixer cannot make that record. Under (b), tie the fallback to the non-root mode only: pass opts.NonRoot (or the runner's nonRoot flag) into LimitCoreDumps and return the EPERM error when it is false. Then a root server never reports success at 0."
  - id: F2
    severity: NIT
    class: design
    location: internal/farmserve/doc.go:91
    carries: F8
    summary: "The probe rows round 1 asked for now exist (prlimit64-skip, prlimit64-read and x32 on amd64). But the gap the doc names for the foreign-architecture refusal is worded wrongly. 'Bound: no test issues a foreign-ABI call' is false, since the probe's x32 row issues one on amd64. What no test reaches is the filter's other-audit-architecture refusal, such as an i386 int 0x80 call."
    fix: "In internal/farmserve/doc.go line 91, replace 'Bound: no test issues a foreign-ABI call, which a Go program cannot make without assembly.' with a sentence naming the untested branch alone. For example: 'Bound: no test issues a call of another audit architecture, such as i386's int 0x80, which a Go program cannot make without assembly; on amd64 a probe row issues an x32 call.'"
prior:
  - id: F1
    status: resolved
    answer: farmEnv now decides by name. Every name gateSetEnvNames returns sends its last entry whatever the session holds; that covers the hub env, the tier env, the build-server switches, GOFLAGS, the run marker and the prebuilt binary. Other names are left out when the session holds them unchanged. tierCommandEnv appends the tier env after gateEnv's hub entries and build-server switches, and TierEnv leaves one GOFLAGS entry last. So the last entry of each name matches the local run's. TestFarmRunRequest pins the equal-to-session hub, build-server and tier entries, and the hub-vs-tier shadow.
  - id: F2
    status: resolved
    answer: The core-limit assertion is its own subtest. It skips with the named prerequisite under a hard limit below 1 and otherwise expects ulimit=0 and core=1 1. The probe lines stay asserted in every environment. The tier1 run in this round shows the subtest SKIP with that message and the parent row PASS.
  - id: F3
    status: resolved
    answer: The prlimit64-with-old call now asks for {0,0}. A lowering is allowed without a filter, so EPERM comes from the filter's rule alone. That holds on a host whose hard limit is 0 and on one where the runner sets 1.
  - id: F4
    status: resolved
    answer: APrebuildBuildsLymWithTheRunsOwnSettings sends a Prebuild request. It asserts the tier-only spawn line, LYM_PREBUILT_LYM under the RAM root's store, and the Go cache filled through the run's settings. It passes in tier1.
  - id: F5
    status: resolved
    answer: TestServerLogsToItsRAMRoot reads lymfarm.log through the server's /proc root link. It asserts a server line and a runner line there and neither on the server's standard error.
  - id: F6
    status: resolved
    answer: prepareRAMRoot calls withLog only on the two paths that return the root. Every nil path returns before any redirect, and a failed open leaves the logger and the runners' stderr on the console.
  - id: F7
    status: resolved
    answer: The filter code is constrained to linux && (amd64 || arm64), and sandbox_linux_other.go refuses with the way forward. GOARCH=riscv64 and GOARCH=arm64 builds of internal/farmserve and cmd/lymfarm succeed in this round.
  - id: F8
    status: open
    answer: The rows exist, but the named gap misstates what is untested; carried as F2.
  - id: F9
    status: resolved
    answer: The environment row sends PATH=<go dir>:/usr/bin:/bin and asserts it exactly.
  - id: F10
    status: resolved
    answer: TestServerLogsToItsRAMRoot's TheServersCoreFileSizeIsOne reads the server's /proc limits line. It skips with the named prerequisite under a hard limit of 0.
  - id: F11
    status: open
    answer: Deferred by the fixer to the parent, and the record holds no added entry since round 1; carried as F1.
  - id: F12
    status: resolved
    answer: openLog's doc, the farmserve doc paragraph and cmd/lymfarm's doc now say the log goes to the RAM root once it is open and to standard error before that. They also say the durable trace sink writes only inside a worktree.
  - id: F13
    status: resolved
    answer: pattern/PATTERN-gate-farm.md maps each clause to what holds it, and the PATTERN.md entry links it with its declared text unchanged. TestRunnerMode and TestRunnerNamespacesAndMounts exist under tier1 as named.
  - id: F14
    status: resolved
    answer: The summary bullet now says only a tier env PATH reaches the farm, since the hub env module refuses PATH.
  - id: F15
    status: resolved
    answer: The fallback reads the limit into readErr and sets err only from the fallback Setrlimit, so an EPERM with a hard limit of at least 1 survives.
  - id: F16
    status: resolved
    answer: The farmserve doc's runner section now says why the runner also removes the session bus variables.
---

### [LOW] LimitCoreDumps reports success at a core limit of 0

**Location:** `internal/farmserve/sandbox_linux.go:20`

**Issue:** Carried from round 1's F11, which the fixer deferred to the run's parent.
The fallback still sets both limits to 0 and returns nil when the process may not raise its hard limit.
Focus question 5 asked whether RLIMIT_CORE 1 is the only outcome that reports success, and it is not.
An error from the first Setrlimit does survive when the limit read fails or the hard limit is already at least 1.
This round's tier1 run under the gate confirms the effect: the gate's hard core limit is 0, so both core-limit-1 subtests skip.
So no test under the gate shows the Goal's RLIMIT_CORE of 1.

### [NIT] The doc names the wrong foreign-ABI gap

**Location:** `internal/farmserve/doc.go:91`

**Issue:** Carried from round 1's F8.
The new probe rows cover the prlimit64 skip, the prlimit64 read and, on amd64, an x32 call.
The doc's bound says no test issues any foreign-ABI call, which the x32 row contradicts.
What stays untested is the refusal of another audit architecture.

## Focus results

- `farmEnv`: every name the gate sets reaches the farm even when the session holds an equal entry, and the last entry of a name wins, as for the local run.
  `gateEnv` appends the hub entries and then the build-server switches.
  `tierCommandEnv` appends the tier env, and `TierEnv` leaves one GOFLAGS entry, last.
  `farmEnv` sends the last entry of each such name, and the tier0 run of `internal/gatecli`, `internal/gaterun` and `internal/farmwire` passed.
- `TestRunnerMode` under a hard core limit of 0: each row still checks what its name states.
  The core-limit subtest skips naming its prerequisite, and the probe lines stay asserted.
  `TestServerLogsToItsRAMRoot`'s core subtest skips the same way.
  I ran both under tier1, and both passed with exactly those two skips.
- The prlimit64-with-old row: it sets `{0,0}` and reads the old limit back.
  Without the filter's RLIMIT_CORE rule that call is a permitted lowering and returns 0, so the row reads `allowed` and fails.
  That holds at a hard limit of 0 and at the runner's 1.
  This is worked out from the code; I did not run it with the rule removed, since this review may not edit the target.
- `prepareRAMRoot`: every nil path returns before `withLog`, so the log stays on the console, and the file opens only for a root the server keeps.
- `LimitCoreDumps`: see the carried LOW finding.

## Rejected

- `_lym/landing/summary.md` still says the BPF assembler lives in `sandbox_linux.go`; since F7 it is in `sandbox_filter_linux.go`.
  It also gives a stale "14 passed" count for `TestRunnerMode` and calls `TestServerLogsToItsRAMRoot` a row of it.
  These are not BLOCKING, and the summary is not in this incremental round's changes file, so none is raised.
- The darwin build of `cmd/lymfarm` fails in `internal/proc`, outside this diff, so it is not raised.
