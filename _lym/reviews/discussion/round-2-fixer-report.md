---
dispositions:
  - id: F20
    disposition: fixed-differently
    reason: "The proposed identity test, the installed lym's path or that path with ' (deleted)', still misses a host lym started from a worktree build, since every spawned lym is named by selfexec.LymBinary after the running binary (internal/selfexec/binary.go:49). D3 instead counts a process whose running binary, opened through /proc/<pid>/exe, carries Go build info naming github.com/Knatte18/loomyard/cmd/lym, the test tools/deploy/main.go:206 uses. The stop also runs the scope stop before the host lym pass, not after, so an operator's waiting lym reed attach ends only after its attach scope (D6)."
  - id: F21
    disposition: fixed-differently
    reason: "Reed's server spawn passes the whole scrubbed environment today (internal/reedengine/lifecycle.go:467-475), so 'the lym variables reed's server spawn passes today' names no list. The allow list keeps lym's own LYM_* variables, which the env module may not set (internal/envconfig/config.go reservedPrefix), drops LYM_LOG_FILE as the watchdog spawn does (internal/reedengine/spawnwatchdog.go:76-85), and applies stripTraceID and stripIdentityEnv; reed's engine scrub is no longer applied, since the list keeps none of its names. The bound also names env.vars as the route for a variable beyond the list."
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed-differently
    reason: "Pinned as proposed from tiocsti in drivers/tty/tty_io.c at v7.1, but the pinned check refutes the Constraint's conclusion: the attach client's process shares the attaching host shell's controlling terminal, so the sysctl alone gates TIOCSTI there. D6's attach now refuses while legacy_tiocsti reads anything but 0, and the Constraint and the D6 criterion say so."
  - id: F24
    disposition: fixed
---

# Round 2 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- F20 (fixed differently):
  - D3's start check counts a host lym process of the hub: any process other than the caller and its ancestors whose canonical cwd lies under the hub root and whose running binary, opened through `/proc/<pid>/exe`, carries Go build info naming `github.com/Knatte18/loomyard/cmd/lym`.
    It finds those by scanning `/proc` as well as through the `runproc` records.
    It names the cases this catches: a dobby on a binary replaced by rename, a dobby from a worktree build, and the unregistered reed watchdog.
  - Verified the review's unverified fact: dobby starts with `cmd.Dir = geom.HubRoot` (`internal/dobbyengine/start.go:320`) and the relay with `cmd.Dir = geom.HubPath` (`internal/slackengine/start.go:96`); the record cites both.
  - D3's stop now runs in this order: the area's scopes, then the host lym processes (unrecorded ones through `runproc.EndProcess`) and the creel daemon, then `kill-server` last.
    This also settles the review's rejected ordering slip (F-I2).
  - D17's `PATTERN-child-processes` bullet adds `lym area stop` to the uses of `EndProcess`.
  - The D3 criterion on a hub running outside an area adds the renamed-binary dobby, the worktree-build dobby and the reed watchdog.
- F21 (fixed differently): D3's boot bullet builds the server environment from an allow list.
  A bound sentence states that a variable outside the list reaches no pane, and names `env.vars` for one a pane needs.
  The D3 environment criterion exports the denied variables and `ANTHROPIC_API_KEY` in the starting shell and asserts that none reaches a pane.
- F22 (fixed): D2's host-side inputs add every hub root the machine record and the area registry list other than this hub's own.
  D2's Bound states that a `write` row on any other directory is writable by every agent and is outside the claim.
  D16 adds that non-claim, and the D2 criterion adds a `write` row on or above another hub's root.
- F23 (fixed differently): the TIOCSTI Constraint pins the check from `tiocsti` at v7.1: `-EIO` on the `legacy_tiocsti` check, then `-EPERM` when `current->signal->tty != tty` without `CAP_SYS_ADMIN`.
  It now says the attach client's process shares the host shell's controlling terminal.
  D6's attach refuses while the sysctl reads anything but `0`, naming the way forward, and the D6 criterion covers that refusal.
- F24 (fixed): the fdinfo Constraint pins `pidfd_show_fdinfo` in `fs/pidfs.c` at v7.1.
  It starts `nr` at `-1` and sets it only while `pid_has_task(pid, PIDTYPE_PID)`.
  The Constraint adds that an unreaped process keeps its pid.
  D8 keeps the fdinfo route.
- Prior F14 (resolved through the added entry): the Open risks bullet "For the parent: P7's stored record and its parts …" and its two following lines are replaced by the text the arbiter's entry gives.
  `_lym/discussion/support-log.md`'s ledger line for that question now records the arbiter's settlement.

The kernel sources were read from `raw.githubusercontent.com/torvalds/linux/v7.1/` and not measured.
No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM: the stop ended the waiting host `lym reed attach` before its attach scope, against D6. Fixed: the scope stop now runs before the host lym pass. fix-way-forward raised the same point outside its lens, merged here.
- fix-claims, MEDIUM: the `LYM_*` description named only log, trace and test settings. Fixed: it now names tmux-config and binary-path settings too, and states that they carry no credential.
- fix-proposal 1, MEDIUM: the exe-path identity missed a host lym from a worktree build. Fixed: the identity now rests on the binary's Go build info.
- fix-proposal 2, BLOCKING: the pinned `tiocsti` check refuted "the sysctl decides nothing" for the attach client's command. Fixed: D6's attach refuses unless `legacy_tiocsti` reads `0`, and the Constraint and criterion follow.
- fix-proposal 3, LOW: the scope stop sat between the host lym pass and `kill-server`, widening the window for a new detached spawn. Fixed by the reorder above, so the host lym pass runs directly before `kill-server`.
- fix-proposal 4, LOW: `LYM_LOG_FILE` passed to panes, and the bound named no route for a proxy variable. Fixed: `LYM_LOG_FILE` is dropped, and the bound names `env.vars`.
- fix-way-forward: no findings of its own.

## Disputed

None.

## Deferred

None.

## Rulings

None.
