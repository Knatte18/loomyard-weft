```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over this diff's changed functions, branches and error paths.

**Cases run**

- `gaterun.RunTiedChild` cancel with `handle == nil`, Linux, live child: correct, with one swallowed failure (finding 2). By the time exec calls `Cancel`, `Start` has returned, so `Setpgid` has already run in the child and `PGID == pid`. `StartTime(pid)` reads the live leader. `KillTree` finds the leader with `pgid == pid` and `start >= recordedStart`, then sends SIGKILL to `-pid`. The `cmd.Process.Kill()` that follows hits a zombie (nil) or a reaped child (`ErrProcessDone`, which exec treats as success). The double kill is harmless.
- Same branch with `StartTime` failing (child already reaped): `StartTime` returns `""`, `ParseUint("")` fails, and `KillTree` returns `false, nil`. The group is not killed and nothing is logged (finding 2).
- Same branch where the pid was reaped and reused: `StartTime` reads the new process's start time. `KillTree` kills group `pid` only if some process has pgid equal to that pid, and Linux keeps a pgid unassigned while any member lives. The only exposure is a reused pid that leads its own group, inside an already microsecond-wide window. Correct for practical purposes; no finding.
- Same branch on Windows: `KillTree` returns `false, nil` and `Process.Kill` kills the child alone, as the comment says. Correct.
- Same branch on the systemd-run scope path: `runMemoryCapped` wraps `cmd.Cancel` and execs through to the command, keeping its pid and group (`internal/proc/memorycap_linux.go:276-286`). Correct.
- `farmserve.goLanguage.runSettings` with no `GOTMPDIR` in the sent environment: `TMPDIR` comes from the override set (`internal/farmserve/language.go:102`), and both `t.TempDir` and the go command's work dir follow it. Correct.
- `runSettings` when the caller sends `GOTMPDIR`: not correct (finding 1).
- `TestRunSettings` `unset` check: `HasPrefix(entry, name+"=")` with `nil` for the dotnet rows. Correct.
- `proc` `TestRunMemoryCapped` stderr capture: `cmd.Stderr` survives both cap paths, and `Wait` drains the copy before `String()` is read. Correct.
- `GOMAXPROCS=2` appended after `os.Environ()` in `memoryHog` and `standIn`: exec keeps the last duplicate, so it wins over an inherited `GOMAXPROCS`. The stand-in's grandchildren inherit it. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/farmserve/golang.go:74`.
   - Summary: a `GOTMPDIR` the caller sends now reaches the farm command unchanged, because the run's override set no longer replaces it. It may point at a caller path that does not exist on the farm, which fails the go command, or at a path outside the run, which breaks the "none of them points outside the run" contract at `internal/farmserve/doc.go:248`.
   - Evidence: the command environment takes the caller's sent entries, and only the override set at `internal/farmserve/runner.go:142` replaces them (`doc.go:244-249`).
   - Evidence: `TestRunnerMode` sends no `GOTMPDIR` (`internal/farmserve/runner_integration_linux_test.go:212-214`), so its new "no `GOTMPDIR`" assertion would not catch this.
   - Fix: drop any sent `GOTMPDIR` from the run's environment instead of only not setting it, and add `GOTMPDIR=/elsewhere` to that test's sent entries.

2. **LOW, design.** Location: `internal/gaterun/child.go:82-83`.
   - Summary: the unread-`StartTime` error is thrown away. When it fails, `KillTree` returns `false, nil`, the group kill is skipped without a log line, and the cancel falls back to the child alone, the exact pre-fix behaviour.
   - Evidence: `internal/proc/tied_linux.go:64-67`.
   - Fix: log when `StartTime` reports false or `KillTree` reports false. Simpler still, send SIGKILL to `-pid` directly on the platforms that have process groups, which needs no start time, since the leader is known alive in this window.

Tool calls:
1. Grepped farmserve for how the run environment is built from the sent entries, and the doc lines on the override set. The context had only doc line 248 onward, not the sent-entry rule.
2. Grepped for the caller-side sent-environment filter and read the `TestRunnerMode` sent entries. The context lacked which entries the test sends.

No throwaway repositories created.
