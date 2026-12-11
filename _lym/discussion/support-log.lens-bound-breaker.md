```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attacking each bound, guard and claim in the record about existing code.

**Findings**

1. **BLOCKING, D2 and D4: the tent controls where creel gets a caller's name, parent and slug.**
   - D2 says the caller is placed by the kernel, so the tent cannot steer it. That holds only for the step from the peer's pid to a pane pid.
   - Creel's strand list maps each pane to a name through `persisted.Name`, read from the worktree's `reed.json` (`internal/creelcli/delivery.go` ~392-403). That file lives in the worktree's `.lym`, which a tent is granted; `RevivalWrap`'s doc says a stored line "lies where the session it starts can edit it".
   - The recorded parent that D4 uses for `end` and `relaunch` also lives in reed state.
   - Counterexample: a tented writer of slug `s1` edits its own strand record in `reed.json` to `Name: <sn>:s2:writer`. Creel then places it as `s2`, and D4 lets it list and end `s2`'s strands. Setting `parent` to itself on a sibling's record lets it end or relaunch that sibling.
   - The acceptance test only forges `LYM_STRAND_NAME`, so it misses this.
   - Fix: take the slug from the pane's worktree location, which creel already does, and read role and parent from a record outside every tent's grants. Do not derive them from the name stored in `reed.json`.

2. **BLOCKING, D4 and D5: a task strand can mint an orch strand.**
   - The start spec checks the role against the grammar only. I found no reserved-role refusal in `shuttlecli` or `shuttleengine/spec.go`.
   - Counterexample: a writer in task `s1` asks for `start` with role `orch`. The child is named `<sn>:s1:orch`, D4 reads it as an orch strand and gives it orch scope.
   - Creel would also stamp its mail as coming from an orch strand of this hub, which agents treat as the operator's delegate.
   - Fix: the broker refuses the orch role, and any role the caller's role may not start, from a task caller.

3. **BLOCKING, D5: the prompt file is a confused deputy that reads files outside the tent.**
   - "files lie outside the target worktree's pair" is a path check, but the runner reads the prompt file outside every tent.
   - Counterexample: `ln -s ~/.claude-account1/.credentials.json <pair>/prompt.md`, then `start` with that prompt file. The host runner follows the link and passes the secret as the child's prompt. The child, tented but able to write its worktree, now holds data the tent could never read.
   - Fix: the tented client reads the prompt and sends it in the request, or the runner opens the file with symlinks refused beneath the pair.

4. **BLOCKING, D7 and the Goal: the check covers one socket, while the goal names every reed socket.**
   - The Goal says "reaches no tmux socket of reed's", but D7 probes only the hub's own reed socket.
   - Every hub's `-L` socket, and the operator's own `default` tmux, sit in `$TMUX_TMPDIR` or `/tmp/tmux-<uid>` (`internal/reedengine/socketfile.go`).
   - Counterexample: hub A's server resolves its sockets under `TMUX_TMPDIR=/run/user/1000`, which is not granted, so A's check passes. A's policy grants `/tmp`, so A's tent reaches `/tmp/tmux-1000/lym-<hubB>-…` and the user's `default` server, whose pane shells run unconfined.
   - Fix: probe the per-user socket directory under both `$TMUX_TMPDIR` and `/tmp`, refusing any connect or resolve grant there, not one socket path.

5. **MEDIUM, D7 and Open risks: the code-run confinement check can stop every gate.**
   - D7 applies the check to `CodeRunConfinement`. Gate tmux-tier tests start their own tmux servers inside the code tent, so a hub's gate policy may grant a socket-capable temp directory.
   - Where that directory is `/tmp` or the reed socket base, every gate tier run is refused, so no run can pass its gate.
   - The open risk names launches only. It should name gate runs too and the way forward for the gate policy.

6. **MEDIUM, D3 bound on relaunch: the switch can turn off before the tent ends.**
   - The bound holds "with the switch on". The broker serves any caller creel places, and a tented session lives on after the operator turns `shuttle.tenting` off, until the switch restart reaches it.
   - Counterexample: in that window, a tented session edits its child's stored line in `reed.json` and sends `relaunch`. With the switch off, `RevivalWrap` replays the line without tenter, in an unconfined pane shell.
   - Fix: the broker refuses `relaunch` (and `start`) while the hub's switch is off, or D3's bound states this window.

7. **LOW, D5: the answer can wait without bound.**
   - "The broker answers once the strand exists" can take a long time. Shuttle's start sits in the account-room wait, which is unbounded and backs off to a minute, and in the API-error hold of up to five minutes per back-off.
   - The tented client blocks on that answer, but the record caps only its later file wait with the keep-warm cap. The cap should cover the request itself, rejoining by run id.

**Claims that held**

- D1: no new grant is needed, since the creel socket is already reached; a tent starts no daemon (`PATTERN-closed-area`).
- D2: off Linux every caller is refused. This holds vacuously, because tenter runs on Linux only.
- D3: requests carry no text, keys or command line. This holds as stated; findings 3 and 6 are the gaps around it.
- Constraint: SO_PEERCRED's pid is translated with `pid_vnr` into the reader's namespace.
- Constraint: a read-only mount does not block a connect. `sb_permission` returns EROFS only for a regular file, directory or symlink, and `unix_find_bsd` never checks mount-level read-only.
- Constraint: tenter needs Landlock ABI 9 and handles RESOLVE_UNIX. A missing layer lets the start go on unless `required: true` is set, and then D7 refuses the launch.
- D5's gate fixer start is placed correctly. A detached runner inside the tent is reparented to tenter's namespace init, which sits in the pane's process tree.
- D6: clearing `LYM_TENTED` makes the process fail on D7's grant. This holds once findings 4 and 5 are fixed.

**Tool calls**

- Bash: grep of `creelengine/peer_linux.go` and reed's state file, to learn where creel's strand names come from. My context had only the subagent's summary.
- Bash: `reedengine/lifecycle.go` stateDir and grep of creel's identity code, to confirm that `reed.json` lives in the worktree's `.lym` and how `PaneOf` resolves.
- Bash: `creelcli/delivery.go` ~380-410 and reed's PanePID sites, to confirm that `Name` comes from the persisted `reed.json`.
- Bash: grep for a reserved-role refusal in `shuttlecli`, `spec.go` and `agentname`, plus `socketfile.go`'s doc, to test findings 2 and 4.
