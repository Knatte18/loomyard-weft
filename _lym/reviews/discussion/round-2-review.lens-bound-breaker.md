```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack every bound, guard and claim in the decision record and report the ones that break.

**Claims attacked**
- D3: the start refusal and `lym area stop` count a record-named pid only when its `/proc/<pid>/exe` is the installed `lym` and its cwd is under the hub root. Broken (F1 below).
- D3: a pid in a forged `runproc` record. Held, because the exe and cwd checks shut that route.
- D3: the creel daemon is found as the holder of `daemon.lock`. Held: `internal/lock/lock.go:27-48` uses gofrs `flock`, a flock(2) lock, so `/proc/locks` names the pid that holds it.
- D3: the host tmux server is found by `SO_PEERCRED` on `/tmp/tmux-<uid>/<hub key>`. Held.
- D3: `lym area stop` ends the host server "last" so that a stop run from a pane ends the rest first. Partly broken (F3 below).
- D2: no write grant may sit on, under or above a host-side input. Broken (F2 below).
- D9: `cap-memory` accepts only filtered pids outside the launcher, the server and attach scopes, and `kill-scope` accepts only pane and run scopes. Held. An agent gains nothing it can't already do by signal inside its own domain. The supervisor's host-side children, Konsole and the relay among them, carry no filter, so the verb refuses them.
- D6: `attach-scope` refuses a caller that carries a seccomp filter. Held.
- D13: the `window` verb passes nothing from the area into Konsole's or the placement child's arguments except the worktree name. Held.
- D13: the only area-written code `deploy` runs on the host is the commit's own. Held: `tools/deploy/main.go` runs only `go build` and git in its own tree (lines 148, 218, 420) and touches no hub or machine record.
- D8: the registry entry is dropped only once the area file is gone and no scope holds a process. Held. An in-area reader is itself in a scope, so it never drops an entry.
- D12: what the relay reads. The board is read as files (`internal/slackcli/wiring.go:209`). One hop not verified: `wireProduction` calls `fabricengine.PrimeName` (`internal/fabricengine/worktreelist.go:170`, which lists worktrees through git) when it gets a location. I didn't confirm whether the relay the supervisor starts goes through that path; `wiring.go:103-109` gives the relay's seams the prime from their caller.

**Findings**

1. BLOCKING, design, `_lym/discussion/decision-record.md:95` (D3: start refusal and `lym area stop`)
   - Summary: a host dobby or pusher started before a deploy by rename is invisible to both the start refusal and `lym area stop`. Its `/proc/<pid>/exe` reads `<install dir>/lym (deleted)`, which is not the installed `lym`, so it matches neither check.
   - Counterexample:
     1. The operator deploys while the hub's host dobby runs. `installBinary` renames the new binary over the old one.
     2. The operator writes the area file and runs `lym area start`.
     3. Nothing refuses. The old dobby keeps running outside the area, reading hub config the agents write and running git over the `.git/config` they write. That is the exit D7's rationale names.
     4. `lym area stop` never ends it either.
   - Only the creel daemon, boardserve, the reed watchdog and the relay exit when their binary is replaced. Dobby (beamcli) and the run pusher are not among them.
   - Evidence: `tools/deploy/main.go:172-183` (install by rename); `internal/proc/process.go:11` (the kernel's `" (deleted)"` suffix on the exe link); the grep for binary-replaced exits matched only `internal/creelengine/server.go`, `internal/boardserve/run.go`, `internal/reedcli/watchdog.go` and `internal/slackengine/relay.go`.
   - Fix: in D3, also count a pid whose exe link reads the installed `lym`'s path with the kernel's ` (deleted)` suffix. Add to the D3 criterion: a dobby whose binary was replaced by rename refuses the start, and `lym area stop` ends it.

2. MEDIUM, design, `_lym/discussion/decision-record.md:61-72` (D2: host-side input rule)
   - Summary: the host-side inputs leave out other hubs' roots and the operator's other git repositories.
   - Counterexample: a `write` row on `~/Code` passes. It lies above the hub root (a derived write grant), it is no dot-entry of `$HOME`, and it holds no listed input. It hands every agent write access to every other hub without an area, including their `.git/hooks`, `.git/config` and `_lym/config`. Host lym, host git and VS Code run those, so the Goal's "persist code that later runs outside it" is broken. D7 protects only area hubs.
   - D2 states no bound for an operator's write row the way D5 states one for `connect` rows.
   - Fix:
     - Add every hub root the machine record and the area registry list to the host-side inputs.
     - State D2's bound: any other directory a `write` row names becomes writable by every agent, and code host programs run from it is outside the claim. Repeat that in D16's non-claims.
     - Add to the D2 criterion: a `write` row above another hub's root is refused.

3. LOW, consistency, `_lym/discussion/decision-record.md:145-152` (D3: `lym area stop` order)
   - Summary: the record says the host tmux server's `kill-server` comes "last", yet the scope stop over the session bus comes after it. A stop run from a pane of that host server is ended by `kill-server` (the pane's hangup) before it stops the area's scopes. This only bites when a host server and live area scopes exist together, which the start refusal makes rare.
   - Fix: in D3, move `kill-server` after the scope stop, or have `lym area stop` ignore `SIGHUP` until it finishes.

**Tool calls**
1. Grepped slackengine and slackcli for board, git and fabric reads, to see whether the relay runs git over the hub. My context lacked the relay's wiring.
2. Grepped `tools/deploy/main.go` for hub, machine-record and lym calls, to test D13's bound on host deploy tooling. My context held only `installBinary`.
3. Grepped for daemons that exit on binary replacement and for the `(deleted)` exe suffix, to test D3's exe check after a deploy. My context lacked both.
4. Read `PrimeName` and the relay wiring, to follow the hop from finding 1's grep. My context lacked both.
5. Grepped `internal/lock` and creel's server for the lock primitive, to test the daemon-lock holder lookup. My context lacked it.
6. Listed `internal/lock` and grepped for `flock`, to confirm the lock is flock(2). Call 5 hadn't settled it.
