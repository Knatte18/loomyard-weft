---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/child_unix.go#lowerGroupPriority
    summary: A per-process nice of 10 does not let interactive programs win the CPU over a gate run, because the gate tree, Chrome and xremap sit in sibling cgroups under a cpu-controlled app.slice, where only cpu.weight divides the CPU between them.
    fix: "Make the tier and build shells run in a systemd user scope with a low CPUWeight, the board entry's other option. In internal/proc, add a `-p CPUWeight=<low value, such as 1 or idle>` property to memoryScopeArgs for the capped path, and start an uncapped tied child in a CPU-only `systemd-run --user --scope --quiet --collect -p CPUWeight=<low>` scope through the same hostMemoryScope().starter probe. Keep lowerGroupPriority only as the fallback where the probe finds no starter. Then make the claim that an interactive program wins the CPU (child_unix.go childNiceness doc, child_windows.go newShellChild doc, the doc.go priority paragraph, and _lym/landing/summary.md under What changes and Design decisions) state the scope and its weight. Unverified: whether runMemoryCapped's scopeStartScript and holder pipes can start a scope without a memory property, since memorycap_linux.go was read only from line 116 to line 194 and from line 268 to line 280."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun_spawn_test.go#TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff
    summary: Run through lym gate test, the test binary has already inherited nice 10 and core limit 0 from its own tier shell, so the test passes with both lowerGroupPriority and the prelude removed. Run any other way, its ps can read nice 0 before setpriority runs.
    fix: "Make the niceness an input of the tier run: a field on testRequest or tierRun, defaulting to childNiceness, that runTiedChild passes to lowerGroupPriority. In the test, read the test process's own nice value with syscall.Getpriority(syscall.PRIO_PROCESS, 0) and request a value above it, such as that value plus 3 and at most 19. Have the command wait before it reads its nice value, for example on a fifo that the test opens for writing once runTier's start has happened, with no sleep. Assert the requested value. The core limit cannot be observed inside the gate, since `ulimit -c 0` lowers the hard limit too. Either have the test assert the prelude only when the test process's own RLIMIT_CORE (syscall.Getrlimit) is above 0 and skip that assertion with a stated reason otherwise, or drop the core-limit assertion and say in the test's doc comment that the gate's own prelude hides it. Also correct the summary.md Tests line \"Before the change it reads the gate's own values\", which are 10 and 0 under the gate."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/prebuild.go:113
    summary: The go build of ./cmd/lym with -p over all cores, and the go list in green.go expandPackages, run as part of every gate run at nice 0 with the gate's own core limit, since only newShellChild's shells get the lowered priority.
    fix: "Give the prebuild's go build (prebuild.go:113) and expandPackages' go list (green.go:632) the same low CPU priority as the tier shells: start them in the low-CPUWeight scope F1 adds, or call lowerGroupPriority on the go build's process group right after its start. That process group comes from proc.ConfigureGroupKill and would need a start hook in place of CombinedOutput. go list is short, and needs no more than a nice of childNiceness set through a SysProcAttr-free path. Name both in the doc.go priority paragraph."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/build.go:44
    summary: No test pins that the build shell gets the low priority and the zero core limit; reverting build.go:44 to a bare exec.CommandContext fails no test.
    fix: "Add a row beside the build tests in internal/gatecli/test_integration_test.go or tierrun_test.go: a build step whose command writes its nice value to a file, with the same injected-niceness and wait mechanics F2 gives the tier test, so the row fails when runBuild stops using newShellChild."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-tests
    location: internal/gatecli/child_windows.go#newShellChild
    summary: No test pins that the Windows shell starts in the below-normal priority class, since the only new test lives in a !windows file.
    fix: "Choose one. Either add a Windows test, in a _windows_test.go file at tier 1, that runs a tier command and reads the shell's class through windows.GetPriorityClass on its process handle, expecting windows.BELOW_NORMAL_PRIORITY_CLASS. Or accept the gap because no gate host runs Windows tests. Unverified: whether any gate.yaml tier runs on Windows."
---

### [BLOCKING] Nice 10 does not reach across the cgroups that divide the CPU

**Location:** `internal/gatecli/child_unix.go#lowerGroupPriority`

**Issue:** The board entry asks for a gate run that interactive programs beat for the CPU at once.
On this host the cgroup v2 `cpu` controller is enabled at every level down to `app.slice`: `cgroup.subtree_control` reads `cpu memory pids` at the root, `user.slice`, `user-1000.slice`, `user@1000.service` and `app.slice`.
The gate's tree runs in `app.slice/lym-pane-134287.scope` (`cpu.weight` 100), or in a fresh `systemd-run --user --scope` under `app.slice` on the memory-capped path, since `memoryScopeArgs` (`internal/proc/memorycap_linux.go:116`) sets no CPU property.
`xremap` runs in sibling `app.slice/xremap.service` and Chrome in sibling `app.slice/app-com.google.Chrome-2679755.scope`, while kwin runs under `session.slice`.
Under group scheduling, sibling cgroups share the CPU by `cpu.weight`, and a task's nice value only divides its own cgroup's share among that cgroup's tasks.
Scheduler autogroups don't apply either, because these tasks are not in the root task group.
So the nice value reorders the gate's processes only against the agent session and the lym verb in the same pane scope, not against xremap or Chrome.
The claims that "an interactive program wins the CPU over a gate run at once" in `childNiceness`'s doc, the Windows `newShellChild` doc, the new `doc.go` paragraph and `_lym/landing/summary.md` are not borne out on Linux.
The entry names the alternative itself: a systemd scope with a low `CPUWeight`.

### [MEDIUM] The new test cannot fail under the gate, and races outside it

**Location:** `internal/gatecli/tierrun_spawn_test.go#TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff`

**Issue:** `gatecli.test` runs inside a tier shell that this change has already given nice 10 and a soft and hard core limit of 0.
The nested `runTier`'s shell inherits both, so `ulimit -c` prints `0` and `ps -o nice=` prints `10` whether or not `lowerGroupPriority` and the prelude exist.
Outside the gate, `cmd.Start` returns once the shell has exec'd (`internal/proc/tied_linux.go:26`), then `StartTime` reads `/proc` and the record goes over a channel before `lowerGroupPriority` runs (`internal/gatecli/child.go:81`).
The inner `sh` and `ps` can read `/proc/$$/stat` first and print `0` on a loaded machine.
The change description's claim that the test reads the gate's own values before the change is true only outside the gate, where those values are 0 and unlimited.

### [MEDIUM] The prebuild's go build and the go list keep normal priority

**Location:** `internal/gatecli/prebuild.go:113`

**Issue:** `prebuildLym` starts `go build -p <parallel> ./cmd/lym` through `exec.CommandContext` with `proc.ConfigureGroupKill`, and `expandPackages` (`internal/gatecli/green.go:632`) starts `go list` the same way.
Both run inside `lym gate test` before or between the tiers, and neither goes through `newShellChild` or `runTiedChild`.
The prebuild compiles on every core, which is the CPU pressure the entry describes.

### [LOW] The build shell's priority and core limit are untested

**Location:** `internal/gatecli/build.go:44`

**Issue:** The build tests cover the build's timeout and exit status only (`TestRunBuildTimeout`, and the build rows of `test_integration_test.go`), so the switch to `newShellChild` at `build.go:44` has no test that fails when it is reverted.

### [LOW] The Windows priority class is untested

**Location:** `internal/gatecli/child_windows.go#newShellChild`

**Issue:** `tierrun_spawn_test.go` is `//go:build !windows`, and no Windows test reads the shell's priority class.
Whether a Windows test is worth adding depends on whether any gate runs Windows tests.

## Rejected

- No test of nice 10 on the memory-capped start path (code-tests, finding 3): that path uses the same `start` closure, and `systemd-run --scope` execs into the shell and keeps its pid and group (`memorycap_linux.go:164-167`). The nice value surviving exec is kernel behaviour, so a row would test the kernel and not the diff. F1 changes this path anyway.
- The verify gate, card-verify and batten land shells through `verifyrun.Run` (`internal/verifyrun/run.go:119`), raised as outside its lens by code-affected-set: their commands hand the work to `lym gate test` keys, whose tier shells this change covers, and the board entry asks only for gate tier runs and their test binaries.

## Focus settled

- Setpriority after start: no process the shell forks before the call keeps nice 0 while it stays in the group, since the group call reaches every member. The test can read the value before the call (F2), and under the gate the read can't fail at all.
- PGID: on the plain, data-limited and scope paths it is the shell's pid with `Setpgid` forced (`tied_linux.go:19`, `tied_linux.go:33`), and `systemd-run` execs, so it is never 0 and never the verb's own group. Not a defect.
- Nice 10 under cgroups and autogroups: it does not deliver the entry's outcome (F1).
- Coverage: tier and build shells are covered. The prebuild and go list are not (F3). Agent sessions and lym daemons outside a gate tree keep their priority, since the verb keeps its own.
- The `ulimit -c 0; ` prelude: dash still execs the last command of the list, exit status and signal delivery are unchanged, and the recorded and logged command text stays the bare command (`tierrun.go:615`, `tierrun.go:623`). The Windows `SysProcAttr` survives `proc.StartTied` and the Windows memory cap, neither of which assigns it. Not a defect.
