---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: deferred
    reason: "Dropping the EPERM fallback makes every tier1 test that starts a runner or a server skip under the gate's hard core limit of 0, which is the case commit 8c0543ba9 added the fallback for; the review itself says keeping it for the non-root test mode is the run's parent's choice. The Goal and D11 ask for RLIMIT_CORE 1 for the server, the runner and its tree and license no 0, so the parent decides between the two."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer-report, code review round 1

## What changed

Commits, in order:

- `fb9ffc6c7` F1: `farmEnv` decides by name.
  `gateSetEnvNames` lists the names the gate sets for a call: the hub env module's, the tier's, `proc.BuildServerOffEnv`, `GOFLAGS`, the run marker and `gateslot.PrebuiltLymEnv`.
  `farmEnv` sends the last entry of each such name whatever the session holds, and leaves out only entries outside that set that the session holds unchanged, as before.
  The `farmDroppedEnv` drop and the path rewrite stay.
  `TestFarmRunRequest` gains a hub entry, a build-server entry and a tier entry that equal the session's and are still sent, and the shadowed `SHADOW` case (session `a`, hub `b`, tier `a`) sends `SHADOW=a` alone.
  The `farmRunRequest` doc, the `gatecli` doc.go paragraph and the change description say the same.
- `ac3e63d3e` F2, F3, F4, F7, F8, F9, F12, F15, F16:
  - F2: the filter row asserts its probe lines in every environment, and a subtest of its own asserts `ulimit=0` and `core=1 1`.
    That subtest skips naming the missing prerequisite when the test's hard core limit is below 1.
  - F3: the probe's `prlimit64`-with-old call asks for `{0,0}`, which only the filter refuses.
  - F8: the probe gains `prlimit64-skip`, `prlimit64-read` and `core-limit-kept` rows.
    No foreign-ABI row exists: a Go program cannot issue `int 0x80` without assembly, so the runner section of the farmserve doc names that gap.
  - F4: `APrebuildBuildsLymWithTheRunsOwnSettings` sends a request with `Prebuild` set over a tree with a `cmd/lym` package.
    It asserts the tier-only spawn line, the binary in the RAM root's prebuilt store and a filled Go cache in the RAM root, which the build only gets from the run's final settings.
  - F9: the environment row sends a `PATH` and asserts the command's `PATH` equals it.
  - F12: the `openLog` doc, the farmserve doc.go RAM root paragraph and the `cmd/lymfarm` doc say that server and runner lines go to the log once the root is ready, and to standard error before.
    They add that the logger's durable trace sink writes only inside a lym worktree.
  - F15: `LimitCoreDumps` reads the current limit into its own error variable, so the original `EPERM` stays when the read fails or the hard limit is at least 1.
  - F16: the first branch of the review's either/or: the runner keeps its session-bus removal, and the doc names why.
- `9c19a49d2` F5, F10: `TestServerLogsToItsRAMRoot` starts a connected server with `LYM_LOG_LEVEL=info` and runs one command through it.
  It reads the log in the server's RAM root through `/proc/<pid>/root`, since the tmpfs is mounted in the server's own mount namespace.
  It asserts the server's `farmserve: connected` line and the runner's `spawning tier command` line are there and in the server's standard error neither is.
  A subtest reads `/proc/<pid>/limits` of the server and asserts a soft and hard core file size of 1.
- `eb759fd4c` F6: `withLog` opens the log only on the two paths of `prepareRAMRoot` that keep the root, so a path that returns nil never redirects the log.
- `d5787b740` F13: `PATTERN-gate-farm` links `pattern/PATTERN-gate-farm.md`, which names what holds each clause.
- `598a5eb7e`: an empty commit that records the loosened core-limit check of F2 as a `Loosened-Check` trailer.
- `d4176b541` F7 (follow-up from the self-check): the filter, its assembler and the offset constants move to `sandbox_filter_linux.go` under `linux && (amd64 || arm64)`.
  `sandbox_linux_other.go`, under `linux && !amd64 && !arm64`, defines `installRunFilter` as an error naming `runtime.GOARCH`.
  This reverses the first F7 approach, which kept `runFilter` compiling everywhere and failed to build on loong64.
  Builds for linux 386, arm, arm64, amd64, riscv64, s390x, mips64, ppc64le, mipsle, loong64 and for windows all compile.
  The same commit rewords the runner section's sentence on the sent entries (a twin of F1).
- Comment repair after the comment gate: the comments added this round in `internal/farmserve/doc.go`, `internal/farmserve/ramroot.go` and `internal/gatecli/farmattempt.go` now break at sentence boundaries, one sentence per line, with no line of 120 characters.
  No code changed.
- F14 and the other claims of the change description changed in `_lym/landing/summary.md`, which no commit covers; `lym loom validate-description` reports ok.

Gates: tier0 over `internal/gatecli`, `internal/pattern`, `internal/farmwire`, `internal/gaterun`, `internal/farmserve` and `cmd/lymfarm` passes.
Tier1 over `internal/farmserve` and `internal/gatecli` passes with 3 skips.

## Red-checks

- `TestFarmRunRequest` (tier0): with the gate-set branch of `farmEnv` disabled, it failed: the sent env lacked `HUB_SAME`, `MSBUILDDISABLENODEREUSE` and `LYM_TEST_TIER`, and held `SHADOW=b`.
- `TestRunnerMode/TheFilterAndTheCoreLimitBoundEveryCommand` (tier1): with the `prlimit64` rule's `RLIMIT_CORE` branch jumping to allow, `prlimit64-with-old` read `allowed`.
- `TestRunnerMode/APrebuildBuildsLymWithTheRunsOwnSettings` (tier1): with `Final.Apply` dropped from the build's environment, the build failed for lack of a `GOCACHE`.
- `TestRunnerMode/ACommandGetsTheRunsEnvironmentOverTheSentOne` (tier1): with the sent entries placed before the base entries, the command's `PATH` was the base `PATH`.
- `TestServerLogsToItsRAMRoot` (tier1): with `logger.SetOutput(file)` replaced, the RAM root's log held no `farmserve: connected` and the server's standard error held it.
  With the runner's `cmd.Stderr` set to the server's standard error, the log held no `spawning tier command` and the server's standard error held it.
- Not red-checked: the two core-limit subtests (`TheCoreLimitStillReadsOneAfterACommandSetsItToZero`, `TheServersCoreFileSizeIsOne`) and the `prlimit64-skip` row's read-back.
  The gate's hard core limit is 0, so the subtests skip there and the read-back is trivially unchanged; a host whose hard limit is at least 1 must run them.
- Every broken line was restored, and `git status` shows only the intended changes.

## Self-check

- fix-code-correctness, LOW: `runFilter` did not build on loong64 (`unix.SYS_SETRLIMIT` is undefined there). Fixed differently from the review's F7 text: the filter code moved under `linux && (amd64 || arm64)` (see `d4176b541`).
- fix-consistency, MEDIUM: the farmserve doc's runner section still said the caller leaves out every entry the session holds unchanged. Fixed in `d4176b541`; the affected-set lens raised the same finding (LOW), merged here.
- fix-consistency, LOW: the change description's `TestFarmRunRequest` line described the old rows. Fixed.
- fix-consistency, LOW: the change description's filter-row bullet described the old probe and kept `ulimit -c 0` in the filter row. Fixed; the stale pass count is a measurement report and stays.
- fix-affected-set, LOW (unchecked, unverified): the change description's Tests bullet; confirmed and fixed with the one above.
- fix-proposal: no findings.

## Disputed

Nothing disputed.

## Deferred

- F11: the EPERM fallback in `LimitCoreDumps` stays.
  Dropping it ends every non-root runner and every `lymfarm serve` under a hard core limit of 0 before any command, which is the gate's own limit, so tier1's farm tests would skip wholesale there.
  The review names keeping the fallback for the non-root test mode as the run's parent's choice.
  F2's skip and F15's separate error variable are done in the keep-the-fallback form the review describes.
  The doc.go "Bound:" sentence stays with it.

## Rulings

No ruling reached this round.
