```yaml
lens: fix-claims
outcome: reported
```

The task was to check every claim the fix added or rewrote against the code at this worktree's HEAD.

**[MEDIUM] Decision record D3, the boot bullet: "lym's own `LYM_*` variables, which carry log, trace and test settings and which the env module may not set"**
- **Summary:** the `LYM_*` wildcard covers more than log, trace and test settings, so this description of what the allow list passes does not match the code.
- **Evidence:** the `LYM_*` names the code reads also include:
  - binary and path overrides: `LYM_BIN` (`internal/agentname/agentname.go`), `LYM_CODEX_BINARY` (`internal/shuttleengine/codexengine/command.go`) and `LYM_PREBUILT_LYM` (`internal/gateslot/pool.go`);
  - `LYM_REED_TMUX_CONF` (`internal/reedengine/tmuxconf.go:18`);
  - `LYM_LOG_FILE`, a host file path. `internal/reedengine/spawnwatchdog.go:76-86` strips it before spawning the watchdog so the operator's log file cannot reroute the watchdog's stderr. The allow list now passes it to every pane.
- The clause "which the env module may not set" is correct: `internal/envconfig/config.go`, `reservedPrefix = "LYM_"`.
- **Way to fix:** describe the `LYM_*` variables accurately, or name exactly which ones the list keeps.

The other claims hold:
- **Dropping reed's scrub is safe.** Its entries are `CLAUDECODE`, `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_` and `CODEX_` (the `ScrubbedEnv` functions in `internal/shuttleengine/claudeengine/scrub.go` and `internal/shuttleengine/codexengine/scrub.go`). The allow list keeps none of them.
- **The two strip functions drop what the bullet says.** `stripTraceID` drops `LYM_TRACE_ID`. `stripIdentityEnv` drops the strand, parent and run-process marks (`internal/reedengine/lifecycle.go:689-716`).
- **The relay's cwd is the hub.** `cmd.Dir = geom.HubPath` (`internal/slackengine/start.go:96`), and `HubPath` is documented as "the hub's directory" (`internal/slackengine/geometry.go:66`).
- **Dobby's cwd is the hub.** `cmd.Dir = geom.HubRoot` (`internal/dobbyengine/start.go:320`).
- **The reed watchdog has no `runproc` record.** `SpawnWatchdog` registers nothing, and in `internal/reedcli` `runproc` is used only to end processes.
- **`EndProcess` fits the use D3 and D17 give it.** It exists with the signature `(pid, startTime, role)` and ends a process that is registered nowhere (`internal/runproc/end.go:137`). The PATTERN background has the `EndProcess` bullet D17 amends (`pattern/PATTERN-child-processes.md:51`).
- **The TIOCSTI constraint matches the source.** At tag v7.1, `tiocsti` returns `-EIO` on the `legacy_tiocsti` check, then `-EPERM` when `current->signal->tty != tty` without `CAP_SYS_ADMIN`.
- **The pidfd constraint matches the source.** At v7.1, `pidfd_show_fdinfo` in `fs/pidfs.c` starts at `nr = -1` and sets it only while `pid_has_task(pid, PIDTYPE_PID)`. The zombie sentence is consistent with that.

Tool calls beyond my context:
1. Grepped slackengine for `HubPath` and reedcli for `runproc`, to check the relay's cwd and that the watchdog is unregistered.
2. Read `HubPath`'s definition and the scrub's assembly in `shuttleengines`, to check that dropping the scrub loses nothing.
3. Read both engines' `ScrubbedEnv`, to list the scrub's actual names and prefixes.
