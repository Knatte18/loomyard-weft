---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: cmd/lym/csharpfixtures_integration_test.go:77
    summary: The diff bounds the dotnet compile, but the farm's own kill lines show the compile was never what put lym.test over 4096 MB, so the goal's find-why is unbuilt and the farm failure stays.
    fix: "The parent's ruling fixes the means (-maxcpucount:1 with DOTNET_gcServer=0), so the fixer cannot change the approach; defer to the run's parent with two choices. (a) Amend the ruling so the task bounds what the kill lines name: lym.test itself at 3032-3055 MB and one Go link process at 646-659 MB, against dotnet 176 MB plus csc 95-113 MB (kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log, 20261214T113545Z-tier1-2645478.log). That means either raising gate.memory_quit_mb for cmd/lym on the farm, a hub config write the hub orch or the operator applies from the prime worktree, or bounding the cmd/lym test that runs the linker (candidates by grep only, unverified which one ran: cmd/lym/crosscompile_test.go, main_integration_test.go, tierpurity_test.go, spawnobservability_test.go, treesitterlink_integration_test.go). (b) Accept the two settings as they stand and file the real cause, the binary's ~3 GB and the linker, as a board note for a new task. In both cases a new commit (never an amend) carries a Root-Cause trailer that names the cause the kill lines show, not the processor count."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: cmd/lym/csharpfixtures_integration_test.go:138
    summary: The new comments claim the compile then stays under the test binary's memory limit and that one build node stops a node per processor; the farm kill lines contradict the first, and the measured build starts no worker node with or without the switch.
    fix: "In runDotnet's doc comment, replace the two added lines (138-139) with one that states what holds: the SDK's csc runtimeconfig asks for the server garbage collector, and DOTNET_gcServer=0 runs every .NET process the test starts under the workstation collector instead. Drop the claim that the compile stays under the test binary's memory limit. At line 76, replace the comment with one saying -maxcpucount:1 caps the build at one MSBuild node, without claiming the build would otherwise start a node per processor."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description's Cause section and its claims that the compile's share grew with the host, and that the change keeps the compile's memory the same on every host, carry no figures and are contradicted by the farm kill lines and by measurement.
    fix: "Rewrite the Cause section from the evidence. The farm kill lines put lym.test at 3032-3055 MB itself, with the 8 processes it started at 1135-1154 MB (link 646-659 MB, dotnet 176 MB, csc 95-113 MB). On a 12-processor host, the fixture build starts 2 processes (dotnet, csc) and peaks at 292-296 MB, with or without -maxcpucount:1 and DOTNET_gcServer=0, and at 303 MB under DOTNET_PROCESSOR_COUNT=128. A fixer can re-measure both on the branch by sampling summed VmRSS of the dotnet build's process tree. Drop the claims that the compile's share grew with the host and that the change keeps it under the limit. Make the text agree with the parent's choice on F1."
---

### [BLOCKING] The bounded compile is not what exceeds the limit

**Location:** `cmd/lym/csharpfixtures_integration_test.go:77`, `:149`, and the `Root-Cause:` trailer of `cf9a7794`.

**Issue:** The board entry asks to find why the `cmd/lym` tier1 binary passes 4096 MB on the farm during the C# fixture compile, and then to raise the farm limit or bound the compile's memory.
The farm's own memory guard lines answer the "why", and the answer is not the compile.
The three kills held 4168, 4190 and 4209 MB.
The binary itself held 3032–3055 MB of that.
The processes it started held 1135–1154 MB: a Go `link` at 646–659 MB, `dotnet` at 176 MB and `csc` at 95–113 MB.

I ran the test's exact build command on this 12-processor host.
It starts 2 processes, `dotnet build` and `csc`, with or without either setting, and peaks at 292–296 MB.
Under `DOTNET_PROCESSOR_COUNT=128` it peaks at 303 MB with or without `DOTNET_gcServer=0`, still 2 processes.

On the focus questions:
- A one-project build starts no MSBuild worker node, so `-maxcpucount:1` changes no process count.
- Of the SDK's runtimeconfigs, only `Roslyn/bincore/csc` and `VBCSCompiler` set `System.GC.Server: true`. `dotnet` and `MSBuild` already run workstation GC.
- The variable does override `csc`'s runtimeconfig: `csc` showed 12 `Server GC` threads by default and 0 with `DOTNET_gcServer=0`. That saved about 3 MB.

The Root-Cause trailer names memory that scales with the processor count, and the evidence does not show it.
The farm tree would still hold about 4.1 GB.
The parent's ruling prescribes these two settings, so changing the approach is the parent's call, and the finding is class `decision`.

### [MEDIUM] Comments claim an effect the evidence contradicts

**Location:** `cmd/lym/csharpfixtures_integration_test.go:76`, `:138-139`.

**Issue:** The doc comment says the compile then holds about the same memory on every host and stays under the test binary's memory limit.
The farm kill lines show the binary over the limit by its own ~3 GB plus the linker, so the second claim is false.
Line 76 says one node keeps the compile from starting a node per processor, but the measured build starts no worker node either way.
The workstation-GC statement itself holds for `csc`.

### [MEDIUM] Change description's cause is unmeasured and contradicted

**Location:** `_lym/landing/summary.md`.

**Issue:** The `## Cause` section and the `## Change` text state that the compile's share grew with the host and that the change bounds it.
The description itself says no memory figures were taken, and the kill lines and the measurements above contradict the claim.
The rubric's agreement-or-improvement rule asks for before and after figures for such a claim.
Its statement that a single node loses no parallelism holds, but only because the build never used a second node.
The `two-way` door and the `tests` blast radius fit a one-file test change.

## Rejected

- The scope lens's finding, raised as class `scope`, is kept as F1 under class `decision`: the parent's ruling fixes the means, so only the parent can change them.
- The correctness lens's BLOCKING finding on the fix's effect is merged into F1, and its two MEDIUM findings on the comments into F2. They describe the same defects.
- The correctness lens left open whether `DOTNET_gcServer=0` overrides `csc`'s runtimeconfig. The handler's thread count settles it: the variable takes effect, and its memory effect is about 3 MB.
