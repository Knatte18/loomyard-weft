```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surrounding text. No further tool calls.

1. **MEDIUM**: the new Bound in `internal/gatecli/doc.go` ("orders these processes only against the others of their own cgroup, such as the session that started the verb") and in `_lym/landing/summary.md` ("such as the agent session in the same pane scope") does not hold for a memory-capped tier.
   - `runTiedChild` sends a tier with `memory_mb` through `proc.RunMemoryCappedVia`, which starts it in its own `systemd-run --user --scope` on a host that can cap one (`memorycap_linux.go:146-177`).
   - The session is then not in that cgroup, and the nice value gives the session no priority over the run. `doc.go`'s Memory guard section describes that path.
   - The summary's reason, "A gate scope of its own with a low `CPUWeight` would leave the pane scope's memory cap, so it is not done here", also covers only uncapped tiers. A capped tier already runs outside the pane scope, so a `CPUWeight` on its scope would lose no cap.

2. **LOW**: the file header of `internal/gatecli/child.go` still says it "runs a tier's or the build's shell as a child tied to this process". It now also holds `runAtLowPriority`, which runs the prebuild's `go build` and the pattern `go list`, neither of them a shell nor tied.

3. **LOW**: the file header of `internal/gatecli/child_windows.go` still says it starts "a tier's or the build's shell on Windows in the below-normal priority class". Its new `startInLowPriorityClass` also serves `go build` and `go list`. The twin header in `child_unix.go` was updated.

4. **LOW**: `internal/gatecli/doc.go` says "On Unix every shell command opens with `ulimit -c 0`, so no process of a tier or the build writes a core dump."
   - The paragraph now names the tier's `go build` of `lym` and its `go list` beside the shells.
   - Both are processes of a tier that start with no shell prelude (`prebuild.go`, `green.go` `expandPackages`), so they keep the verb's core limit.

5. **LOW**: the file header of `internal/gatecli/tierrun_spawn_test.go` lists what the file covers (the vstest verdict, the env line, the escaped-process kill). It leaves out the priority and core-limit test, which now also covers the build's shell through `runBuild`.
