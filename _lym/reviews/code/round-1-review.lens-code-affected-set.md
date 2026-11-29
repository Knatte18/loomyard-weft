```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what the diff's changes force outside the lines they touch. The diff leaves no member of any affected set wrong.

**Per change, the set found:**

1. **`newShellChild`, which replaces `verifyrun.ShellFor` plus `exec.CommandContext` in `runInvocations` and `runBuild`.**
   - These two are its only callers: `internal/gatecli/tierrun.go:618` and `internal/gatecli/build.go:44`. Nothing else in gatecli calls `ShellFor` now. Covered.
   - The recorded and logged command text is still the bare `command` or `step.Command`, never the prelude: `tierrun.go:623` logs `command`, `commands = append(commands, command)` records it, and `build.go:49` logs `step.Command`. No run record, log line or test asserting a command string changes. Covered.
   - The spawn is still logged at both sites, so `PATTERN-child-processes` (`pattern/PATTERN-child-processes.md:7-9`) still holds. Covered.
   - `doc.go:556-560` documents the tied shell's bound that "a command the shell forks rather than replaces outlives a hard kill". The prelude does not change whether dash replaces the last command. I checked this on dash 0.5.12: `sh -c 'ps -o comm= -p $$'` and `sh -c 'ulimit -c 0; ps -o comm= -p $$'` print the same thing, so that doc stays true. Covered.
   - The exit-code contract at `doc.go:563` is untouched: `ulimit` is not a special builtin, so a failing prelude does not end the shell. Covered.
   - The Windows `SysProcAttr` that `newShellChild` sets is not overwritten later. `proc`'s `startPlatform` in `tied_windows.go` and `runMemoryCappedPlatform` in `memorycap_windows.go` never assign it, and `HideWindow`, `Detach` and `DetachBreakaway` in `proc_windows.go` are not called on this path. Covered.
2. **`lowerGroupPriority` called in `runTiedChild`.** Its only call site is `child.go`'s `start` closure. That closure serves both the direct path and the path through `proc.RunMemoryCappedVia`. The `runTiedChild` doc comment (`child.go:48`) and the package doc (`doc.go:573-580`) both describe it. Covered.
3. **`doc.go` section.** It sits inside gatecli's own doc and documents only gatecli, as `PATTERN-code-conventions` requires. Covered.
4. **The new test in `tierrun_spawn_test.go`.**
   - It uses `tiergate.Require(t, 1)`, which is the tier for a spawning test per `pattern/PATTERN-test-speed.md:13`.
   - The file's `//go:build !windows` constraint names no tier tag, which `PATTERN-test-speed.md:25` forbids only for tier tags.
   - Covered.
5. **Repository rules.**
   - `PATTERN-shell-guard-table` governs pane-shell strings, so it does not apply to a gate child's command string.
   - `PATTERN-leaf-packages` does not apply, because gatecli is not a leaf package, and `golang.org/x/sys/windows` is already a dependency through `proc`.
   - Covered.
6. **Commit messages and departures.** There is no `Pattern-Departure:` or `Loosened-Check:` trailer. The `Root-Cause:` trailer on `ea4d5eb27` names a defect the diff removes: the shells inherited the gate verb's core limit and nice value. Covered.
7. **Declared PATTERN changes.** The directive declares none, so nothing is checked.

**Findings:** none.

One item is outside my lens, for the scope and handler review: these paths still start commands at normal priority with no core-limit change. They are `verifyrun.Run`/`RunTied` (verify gate, card-verify, batten land) at `internal/verifyrun/run.go:119`, the `go list` in `internal/gatecli/green.go:632`, and the `go build` of lym in `internal/gatecli/prebuild.go:113`.

**Tool calls:**
1. Grepped gatecli for `cmd.Args`, `ShellFor`, `ulimit` and `nice`, plus the spawn-log lines and the logging rule in `pattern/PATTERN-child-processes.md`. The context lacked the other readers of the shell command and that background rule.
2. Grepped the repo for docs naming the gate shell or priority, and read the shell lines of `internal/gatecli/doc.go`. The context lacked the doc's other shell claims.
3. Read the head of `internal/gateslot/priority.go` and checked the `driftengine` hits, plus a first dash test. I needed to rule out unrelated priority docs and to check whether the prelude changes exec behaviour.
4. Compared dash's handling of the last command with and without the prelude, and checked the dash version. This verified that the hard-kill bound in `doc.go` still holds.
