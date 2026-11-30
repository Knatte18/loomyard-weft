```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision's mechanism run end to end on one concrete case, checked against its own stated purpose.

**Decisions walked**
- **D1**, a pane process connecting to the bus: purpose met. It is refused at path lookup with no supervisor in the path.
- **D2**, an area file whose `write` row is `~/.local/bin`: purpose met. The rule refuses it through the `PATH` and dot-entry inputs. Removing the area file while a pane lives keeps the hub refused through the registry entry.
- **D3 (start over a live hub)**, a hub running outside an area since the last deploy, with dobby and a pusher alive: purpose **not met** (F-W1).
- **D3 (boot environment)**, an operator whose host shell exports an API key and then runs `lym area start`: purpose **not met** (F-W2).
- **D3 (stop)**, a stop run from a pane of the host server: purpose met for the processes the start check finds. The host server is killed last.
- **D4**, a `clone3` call with `CLONE_INTO_CGROUP`: purpose met. It fails with `ENOSYS`.
- **D5**, a creel daemon restarted after the area starts: purpose met through the directory grant on the creel root.
- **D6**, the `window` verb's attach, then `detach-client -E`: purpose met. The scope is made before the filter, the client keeps its pid across `-E`, and the supervisor ends the scope.
- **D7**, `<hub>/wt` swapped for a link into the area root before Konsole starts: purpose met. The pre-run's area-root cwd check refuses before anything is read.
- **D8**, a cross-hub post from a pane: purpose met.
- **D9**, a gate tier with a limit, run from a pane: purpose met. The held child is in the pane scope, descends from the launcher and carries the filter, and its run scope gets `MemoryMax`. With a limit of 0 it gets the pane's limits.
- **D10, D11, D12**, an agent launch, a background pusher's push, and `slack-relay start`: purpose met.
- **D13 (deploy)**, a Land row in Stage 2: purpose met. The pending deploy is recorded and the operator confirms over the shown range.
- **D13 (hibernate)**: purpose met. `systemctl hibernate` needs logind, which is denied inside the area, so the verb route is required.
- **D14 to D17**: purpose met.

**F-W1 — BLOCKING, design, `_lym/discussion/decision-record.md:92-97` (repeated at 145-149)**
- **Summary:** D3 counts a process named in the hub's records as a host-side hub process only when its `/proc/<pid>/exe` "is the installed `lym`". After any deploy, a long-lived process still running the old binary has an `exe` link that reads `<install dir>/lym (deleted)`, so it never matches.
- **Why it matters:** `installBinary` replaces the binary by rename, which unlinks the old inode (`tools/deploy/main.go:167-182`). Only the creel daemon, boardserve, the reed watchdog and the Slack relay exit when their binary is replaced. Those four are the only non-test files that hold the binary-replaced check, found by grep. Dobby, the run pushers (`internal/runpusher/start.go:196-210`, registered under `HubOwner`) and run processes keep the old binary. So `lym area start` does not refuse while such a dobby lives, `lym area stop` does not end it, and it keeps running over the hub outside the area. That is the gap F1 closed for every other host process.
- **Fix:** accept an `exe` link that resolves to the install directory's `lym`, or to that path with the kernel's ` (deleted)` suffix. Alternatively, compare the process's executable by the install path recorded at its start. Add the case to the D3 tier2 criterion at line 633: the hub's dobby started before a rename deploy is found and ended.

**F-W2 — BLOCKING, design, `_lym/discussion/decision-record.md:116-121`**
- **Summary:** the server environment that every agent inherits is built from the supervisor's own environment, which `lym area start` inherits from the operator's host shell. It is filtered by a deny list (reed's scrub of engine-injected prefixes, `stripTraceID`, `stripIdentityEnv`, then five named variables).
- **Why it matters:** any other secret in the operator's shell, such as `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `AWS_*`, reaches every pane. That breaks the Goal's "read a secret outside it". D6 already treats the host shell's environment as untrusted for the attach client and builds that environment from an allow list. The server, which every agent inherits, gets no such list. Evidence: `internal/reedengine/lifecycle.go:466-475` (`clean, stripped := e.scrub.Apply(os.Environ())`) and D6 at `decision-record.md:257-261`.
- **Fix:** build the server environment from an allow list, as the attach's is built. Take `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `LANG`, `LC_*` and `TZ`, then add the entries D3 sets: `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE`, `GOMODCACHE` and D11's `GIT_CONFIG_*`. Name the list in D3. Extend the D3 environment criterion at line 637: a variable exported in the shell that runs `lym area start`, outside the allow list, is absent from a pane.

**Tool calls**
1. Grepped for the binary-replaced check across `internal/` and for the `daemon.lock` path. I needed to know which long-lived host processes outlive a deploy on the old binary, and the manifest held only creel's poll.
