```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens, which traces each change in the diff to the board entry's goal points and each goal point back to a change.

**Decisions** (board entry under `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** every gate tier run, and the test binaries it spawns, starts at low priority (nice 10 or more, or a systemd scope with a low `CPUWeight`), so interactive programs win the CPU.
- **G2:** agent sessions and lym daemons keep normal priority.
- **G3:** crash tests' shell children write no core dumps, either through SIGTERM or SIGKILL or through `RLIMIT_CORE` 0 for test children.

**Changes → decision**
- **C1** — `newShellChild` with the `ulimit -c 0; ` prelude (`child_unix.go`), plus the Windows `newShellChild` (`child_windows.go`): G3, and G1 through the Windows below-normal priority class.
- **C2** — `lowerGroupPriority` (`child_unix.go:93`, Windows no-op) and its call in `runTiedChild` (`child.go:81`): G1.
- **C3** — `tierrun.go:618` and `build.go:44` switched to `newShellChild`, with their imports trimmed: G1 and G3. The build step is part of the same `lym gate test` run and spawns the tree's compiles, so it traces.
- **C4** — the new `doc.go` paragraph and the `runTiedChild` doc line: forced by C1 and C2.
- **C5** — `TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff`: forced by C1 and C2.
- **C6** — commit b37b78163, comment line breaks only: forced by C4.

**Decision → changes**
- **G1** → C1 (Windows), C2 and C3. The coverage is partial; see F1 and F2.
- **G2** → nothing needed. The verb keeps its own priority, and nothing the diff touches starts an agent session or daemon outside a gate tree.
- **G3** → C1 and C3.

**Findings**

1. **MEDIUM, scope.** Location: `internal/gatecli/prebuild.go:113`, `internal/gatecli/green.go:632`.
   The `go build` of `./cmd/lym` that `lym gate test` runs before its tiers, with `-p parallel` over all cores, still runs at nice 0. So does the `go list` from the same verb. Both are CPU-heavy parts of a gate run that G1 asks to start at low priority.
   Only shells built by `newShellChild` get the lowered priority. These two spawn `exec.CommandContext` directly, so they get neither the priority nor the zero core limit.
   Evidence: `prebuild.go:113` (`exec.CommandContext(ctx, goBinary, "build", ... "./cmd/lym")`) and `green.go:632`.

2. **BLOCKING, design.** Location: `internal/gatecli/child_unix.go:93`. G1 is built in form but not in outcome.
   On this host the cgroup v2 `cpu` controller is enabled all the way down to `app.slice`. The gate's tree runs in `app.slice/lym-pane-134287.scope` (`cpu.weight` 100), and on the memory-capped path in its own `systemd-run --user --scope`. Chrome runs in sibling `app-com.google.Chrome-*.scope` and `xremap` in sibling `xremap.service`.
   A task's nice value weighs only against tasks in its own cgroup, so nice 10 does not let Chrome or `xremap` win the CPU over the gate. The entry's other option, a scope with a low `CPUWeight`, would.
   The claims "an interactive program wins the CPU over a gate run at once" (`child_unix.go:74-75`, `doc.go:139`, `summary.md`) are not borne out.
   Evidence: the `/sys/fs/cgroup/.../cgroup.subtree_control` reads (`cpu memory pids` at every level), `/proc/&lt;pid&gt;/cgroup` for xremap 95237, Chrome 2679755 and this pane, and `memorycap_linux.go:116-119` (the scope args set no `CPUWeight`).
   This is a design finding. I list it here because it leaves G1's stated outcome unbuilt; the handler can dedup it.

**No scope finding** for unrequested changes: every hunk traces to G1 or G3, or is forced by one that does.

**Tool calls**
- One grep of `internal/cardverify` and `internal/verifytree` for `lym gate test` / `go test`, plus `ConfigureGroupKill`'s definition, to see whether the verify gate and card-verify paths run their tests through `lym gate test`. My context held only the `verifyrun.Run` call sites, not what those paths' lines run.
