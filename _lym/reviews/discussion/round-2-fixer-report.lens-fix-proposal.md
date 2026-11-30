```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out (F20 to F24) and build cases where the proposed change is wrong.

1. **[MEDIUM] F20: the identity test still misses host lym processes running a binary other than the installed `lym`** (D3 start bullet: "whose `/proc/<pid>/exe` link reads the installed `lym`'s path, or that path with the kernel's ` (deleted)` suffix").
   - Every spawned lym, dobby included, is named by `selfexec.LymBinary`, which returns `os.Executable()`, the running binary, and not the installed one (`internal/selfexec/binary.go:48-50`).
   - A strand pane's prelude puts the spawning lym's directory first on `PATH` (`internal/envconfig/config.go`, the `reservedPath` comment). So a hub whose server or dobby was started from a worktree build or a prebuilt gate binary propagates that path.
   - Concrete case: a host dobby started by a worktree-built `lym` has an exe outside the installed path. It passes the start check, `lym area stop` does not end it, and it keeps running git over agent-written `.git/config`. This is the same class of miss F20 was raised for.
   - Evidence: the cited lines, and `PATTERN-child-processes` ("a pinned or spawned lym is named via `selfexec.LymBinary`").

2. **[BLOCKING] F23: the pinned `tiocsti` check refutes the Constraint's conclusion for the attach client's command** (TIOCSTI Constraint: "a host shell's terminal already controls that shell's session, so no area process injects input there through `TIOCSTI`; the sysctl decides nothing for the area").
   - The pinned check shows the controlling-terminal test and `legacy_tiocsti` are the only two gates.
   - The attach client's process is a child of a host `lym reed attach` run from a host shell, and it shares that shell's session and controlling terminal (D6).
   - A `detach-client -E` command an agent sends runs in that process, so `current->signal->tty == tty` holds for it.
   - That terminal fd was open before the attach applied its ruleset, so Landlock's ioctl right does not cover it.
   - On an area kernel with `legacy_tiocsti` at 1, that command can queue bytes in the line discipline. The host shell reads them after `lym reed attach` exits, which is an act outside the area.
   - D6's "no process of the attach scope holds the terminal when a host process gets it back" does not stop queued input.
   - So the claim "the sysctl decides nothing for the area, and the area refuses no setting of it" is false. The start would need to refuse `legacy_tiocsti` at 1, or D16 would need to state this exit.
   - Evidence: `drivers/tty/tty_io.c` v7.1 lines 2277-2281 as quoted in the Constraint; D6's attach bullets.

3. **[LOW] F20 and the reordered stop: `kill-server` now runs after the scope stop, which widens the window between ending host lym processes and ending the host server** (D3 stop: "first the host lym processes …", "Last, it ends the tmux server … with `kill-server`").
   - Host panes keep running agents through the bus round-trip of the scope stop.
   - An old-binary host lym process in such a pane, which predates the spawn-site refusals, can start a detached dobby in that window. `proc.Detach` keeps it alive through `kill-server`, and no second pass ends it.
   - Evidence: `internal/dobbyengine/start.go:320-322` (`proc.Detach`).
   - Before the reorder, the window was only the host-lym pass followed directly by `kill-server`.

4. **[LOW] F21: the allow list passes every `LYM_*`, `LYM_LOG_FILE` included, which the watchdog spawn deliberately strips** (D3 boot: "lym's own `LYM_*` variables").
   - A host `LYM_LOG_FILE` points every in-area lym's log at a host path the area cannot write.
   - Evidence: `internal/reedengine/spawnwatchdog.go:34,76-85`.
   - The allow list also drops `HTTP(S)_PROXY`, `NO_PROXY` and `SSL_CERT_FILE`, and the record does not say how an operator who needs one passes it in (for example env.yaml). The bound sentence names no way forward.

F22 and F24: no case found. Other hub roots as inputs and the fdinfo pin both hold.

Tool calls:
- Read `selfexec.LymBinary` and the engine scrub declarations in `shuttleengines.go`, to test whether F20's exe identity covers every spawned lym and whether dropping the scrub passes any engine key. My context lacked both.
- Read claudeengine and codexengine `ScrubbedEnv`, to check whether any scrubbed key is a `LYM_` name the allow list would now pass (none is). My context lacked them.
