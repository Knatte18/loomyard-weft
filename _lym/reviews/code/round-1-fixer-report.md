---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The premise holds: a nice value orders processes only within one cgroup. The proposed CPU-only scope would move an uncapped tier out of the pane scope and so out of its memory cap (memory.max 8589934592 on this host, set by reed.pane_memory_max_mib), and no tier of this hub sets memory_mb. Choosing between that, a low CPUWeight on every strand pane scope, or accepting the bound is a tradeoff for the parent. Only the false claims were corrected."
  - id: F2
    disposition: fixed-differently
    reason: "The niceness is injected and the requested value asserted as proposed. The test reads its own value with ps, since syscall.Getpriority on Linux returns 20 minus the nice value. The command polls for the wanted value instead of waiting on a fifo, since runTier exposes no signal that the priority is set. The core limit is asserted on the shell's command line, which holds under a zero hard limit too."
  - id: F3
    disposition: fixed-differently
    reason: "Both commands run at the low priority as proposed, but go list also gets a process group of its own through proc.ConfigureGroupKill. setpriority on a single pid sets one thread of a Go process on Linux, while the group call reaches all of them."
  - id: F4
    disposition: fixed-differently
    reason: "A build row was added, but the nice value alone cannot fail on a revert of build.go to exec.CommandContext, since runTiedChild lowers the priority whatever built the command. The row also asserts that the shell's command line opens with the core limit prelude, which does fail on that revert."
---

## Changes

- F2, F3, F4 (commit `178799e38`):
  - `testRequest.niceness` reaches `lowerGroupPriority` through `runTiedChild`; 0 means `childNiceness`.
  - `runAtLowPriority` runs the prebuild's `go build` and the pattern `go list` at the low priority, and `startInLowPriorityClass` covers Windows.
  - `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` replaces the earlier tier test and covers the tier's and the build's shell.
  - The commit carries a `Loosened-Check` line for the replaced assertions.
- F1, claims only: the `childNiceness` doc, the `doc.go` priority paragraph and `_lym/landing/summary.md` no longer say an interactive program wins the CPU, and state the cgroup bound.
  The Windows `newShellChild` doc keeps its claim, since cgroups do not apply there.
- F2, description: the summary's Tests section no longer says what the test reads before the change.
- Commits `c7a53c339` to `0e8a00f9b` carry the self-check fixes.
- A last commit repairs the comment lines the round had wrapped mid-sentence, in `child_unix.go`, `child_windows.go`, `doc.go` and `tierrun_spawn_test.go`.
  It changes comments only.

Verification: `lym gate test --tier 1 ./internal/gatecli` passed after that comment repair.
The run after the last test edit showed every row of the new test passing.
`--tier 0` on the same package passed after the `178799e38` changes.
`go vet ./internal/gatecli` passed for the host and for `GOOS=windows`, and `lym loom validate-description` passed.

The default-value row skips in a test process already at nice 10 or higher, which includes a gate run by a `lym` built from this change.
Under such a run no test pins the default of 10.

## Self-check

- fix-code-correctness, MEDIUM, no test pins the default nice value: fixed as proposed (`ATiersShellByDefault`).
- fix-code-correctness, LOW, a requested value of 0 would read as the default: fixed (the requested value is at least 1).
- fix-consistency, MEDIUM, the cgroup bound did not hold for a capped tier: fixed in `doc.go` and the summary.
  A `CPUWeight` on the capped tier's own scope is left with F1.
- fix-consistency, LOW, `child.go` header stale: fixed.
- fix-consistency, LOW, `child_windows.go` header stale: fixed.
- fix-consistency, LOW, the core dump sentence covered the `go` commands: fixed.
- fix-consistency, LOW, test file header stale: fixed.
- fix-affected-set, MEDIUM, other `go list` runs keep normal priority: fixed differently.
  They are stated as a bound in `doc.go` and the summary rather than lowered:
  they run in `internal/impactset` (`derive.go`, `guards.go`, `mains.go`), outside the files F3 names, and list packages without compiling.
- fix-proposal, LOW, the production default is asserted by no test: fixed with the first item above.

## Disputed

## Deferred

- F1.
  The run still gains no priority over a program in another cgroup, such as the desktop or a user-space key remapper, so the outcome the review asks for is not delivered.
  The choices:
  1. Give every strand pane scope a low `CPUWeight` where `proc.CapProcessMemory` creates it.
     The memory cap stays and gate runs inherit the weight, but agent sessions yield to desktop programs too.
  2. Start tier and build shells in their own low-weight scope, with a memory limit of their own.
     They leave the pane's memory budget, and the memory guard's reading of the verb's cgroup no longer covers them.
  3. Accept the bound as now documented.

  A `CPUWeight` on the capped path alone would change nothing on this hub, which declares no `memory_mb`.
  The fact the review left unverified: `scopeStartScript` exits 125 unless the scope's `memory.max` equals its first argument,
  so it cannot start a scope without a memory property as it stands (`internal/proc/memorycap_linux.go`).

## Rulings
