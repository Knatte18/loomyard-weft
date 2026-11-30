```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guard and claim the record makes about existing code.

**Claims attacked**
- Goal / D2 / D3, "with it on, nothing starts when the area cannot": **broken**. Turning the area on over a live hub leaves its host-side processes running (F1).
- D2 bound, "an agent cannot turn the area off or widen it": held against agents. It is **broken** for the host-input list, which leaves out the host's PATH and autostart directories (F3).
- D3, the order of `no_new_privs`, Landlock with TSYNC, then seccomp with TSYNC: held; it is measured in Constraints.
- D3 inside test, "no area process can leave its scope": held (`/sys` read-only, `clone3` refused, bus granted nowhere, `cap-memory` is limited to pane and run kinds).
- D3, the `SO_PEERCRED` check on the supervisor's socket: held, since the record and the socket sit in a directory the area cannot write.
- D3 `boot` bound, worktree whose canonical parent is the hub root: held, because the launcher runs inside the area.
- D3 symlink rule (`openat2` under the hub root, area root and creel directory): held for opens. It does not cover a working directory handed to Konsole or attach (F2).
- D4, `clone3` and foreign-ABI refusal with glibc falling back: held.
- D5, "no read/write/exec grant carries the right": held.
- D5, `/tmp` aging: held. tmpfiles skips live sockets, and the root plus the hub's own directory are refreshed.
- D5 / D8, "only lym binds under the creel root": held as worded. Area agents can bind in their own directory, and D8's bound says so.
- D6, the attach client's extra grant reaches only the same area's sockets: held.
- D6 / D16 pseudo-terminal bound: the stated part holds. Its decisive fact is missing (F6).
- D7, cwd-walk refusal and nested `.git`: held for a static cwd. Defeated through the `window` verb by a path swap (F2).
- D8, `SO_PEERPIDFD` guard against a reused pid: held.
- D8, confirm spoofing from an area hub: held as bounded; the trust bound already admits it.
- D8, a sender claiming a non-area hub: held, because the confirm goes to the claimed hub's real socket.
- D8, one daemon for at most one poll across the socket move: held.
- D9, `cap-memory` and `kill-scope` bounds: held. Only in-area denial of service is possible.
- D9, "the memory caps go through a supervisor verb": **broken** one hop past the cited functions. Gate runs use `RunScopedVia` (F5).
- D11, an empty `credential.helper` through `GIT_CONFIG_COUNT` resets the helper list: held.
- D12, a signal from the area to the relay is refused by Landlock's signal scope: held.
- D12, the relay acts on area-written input: held as bounded.
- D13 `hibernate` (per-hub pause as today): held.
- D13, title and arguments: held. The path's content is not fixed after the check (F2).
- D13, "the only area-written code run on the host is the landed commit's", with the on-branch check proving the commit landed: **broken** (F4).
- D7 / D16, "the operator's own git or VS Code over the hub is outside lym's reach": the stated part holds. Other host git consumers are not named (F7).

**Findings**

F1 — BLOCKING · design · `_lym/discussion/decision-record.md` D2/D3 (lines 15, 75–83, 126–131, 250–253)
- **Summary:** turning the area on over a running hub leaves the hub's host-side tmux server, the agents in its panes, its dobby and its creel daemon running unrestricted, and lym gives the operator no way to end them.
- **Counterexample:**
  - The hub runs today on `/tmp/tmux-<uid>/lym-<base>-<h>`. The operator writes the area file and runs `lym area start`.
  - D3's start checks only the supervisor and the area's scopes, so it boots a second server under the area root.
  - The old server and its agents keep host-wide reach (bus, `systemd-run`, other hubs' panes).
  - D7 now refuses every host `lym` verb over the hub, `lym reed kill` and `lym beam stop` included. `lym area stop` signals only pids in area scopes.
  - The host creel daemon keeps the hub's `daemon.lock` and binds the same `creel/<shortname>-<h>/creel.sock`, so in-area clients reach a host daemon.
    D8 limits verbs only for peers inside *another* hub's area, so that daemon serves them every verb.
- **Evidence:** record lines 75–83 (start checks), 126–131 (stop scope), 250–253 (D7 refusal), 307–312 (socket placement).

F2 — BLOCKING · design · `_lym/discussion/decision-record.md` D13 `window` / D7 attach (lines 405–411, 262–264, 133–139)
- **Summary:** an agent can swap the checked worktree path for a link into a fake hub, so the host's `lym reed attach` treats it as a hub with no area and runs an agent-named tmux on the host.
- **Counterexample:**
  1. An agent asks `window` for `<hub>/wt`, a real directory, and the check passes.
  2. Before Konsole starts, the agent renames `<hub>/wt` away. The hub root is writable inside.
  3. It replaces `<hub>/wt` with a symlink to `/tmp/lyma-<uid>-<h>/fake/wt` (the area root is writable), where it has built a `.git`, a `_bolt` and a reed config whose `tmux` names a script.
  4. Konsole's workdir and the attach's cwd follow the link. D7's cwd walk finds no area file above `/tmp/lyma-…/fake`.
  5. Attach then runs as it does today: `c.eng.TmuxPath()` comes from that hub's reed config.
  - D3's symlink rule governs `openat2` opens under the hub root only, not a working directory handed to Konsole or attach.
- **Evidence:** `internal/reedcli/attach.go:53,98` (`CheckTmuxFloor(c.eng.TmuxPath())`, `handOver(c.eng.TmuxPath(), …)`); `internal/reedengine/config.go:20,67` (`tmux` is `CategoryExecutable`); record lines 133–139, 409, 425.

F3 — MEDIUM · design · `_lym/discussion/decision-record.md` D2 (lines 56–65)
- **Summary:** D2's host-input list leaves out the host PATH directories and the shell-startup, autostart and systemd-user files, so a `write` grant such as `~/.local/bin` or `~/.config/autostart` passes the start check.
- **Counterexample:** the supervisor resolves `tmux`, Konsole and `systemctl` from `PATH` on the host, so a planted `~/.local/bin/tmux` runs outside the area. That breaks the Goal's "persist code that later runs outside it".
- **Evidence:** record lines 56–63 (the list), 98 (`PATH` or the file's `tmux`), 407, 412.

F4 — MEDIUM · design · `_lym/discussion/decision-record.md` D13 deploy bound (lines 413–427), with D11 (lines 358–364)
- **Summary:** the bound rests on the commit being on `deploy_branch`, but D11 gives agents a token that can push. An agent can push any commit to `main` and record it as pending.
- **Effect:** the on-branch check proves only what an agent already controls. The rationale's "would run any commit an agent pushed" still holds.
- **Fix direction:** state that bound, or require branch protection or operator review of the commit before `lym area deploy`.
- **Evidence:** record lines 364, 413–416, 422, 426–427.

F5 — MEDIUM · design · `_lym/discussion/decision-record.md` D9 (lines 325–338)
- **Summary:** D9 routes only `CapProcessMemory` and `RunMemoryCapped`. Every gate run goes through `proc.RunScopedVia`, which inside an area silently degrades.
- **What happens:**
  - D3 keeps `XDG_RUNTIME_DIR`, so `namesUserBus` is true and the probe runs `systemd-run`, which the area refuses.
  - The starter is then empty, and `MemoryCapCoversTree` turns false.
  - A capped run falls back to a per-process `RLIMIT_DATA`, and a limit of 0 starts the run in place with no scope and no low CPU weight.
  - The test kit's `tmuxrec` calls `CapProcessMemory` without going through any verb.
- **Evidence:**
  - `internal/proc/memorycap_linux.go:61` (`userBusEnvPrefixes`)
  - `internal/proc/memorycap_linux.go:113–128` (probe)
  - `internal/proc/memorycap_linux.go:172–189` (`runScopedPlatform`)
  - `internal/proc/memorycap_linux.go:252–254` (fallback)
  - `internal/gaterun/child.go:93`
  - `internal/testkit/tmuxrec/record.go:108`
  - record lines 100–102

F6 — MEDIUM · design (unpinned tool fact) · `_lym/discussion/decision-record.md` D6 bound / D16 / Open risks (lines 241–242, 455, 528–529)
- **Summary:** the pseudo-terminal bound says "open, read and write" but never settles whether an area process can inject input into a host shell with `TIOCSTI`. D6 grants every right but `RESOLVE_UNIX`, `IOCTL_DEV` included, on `/dev/pts`.
- **Why it matters:** with `TIOCSTI` the area falls entirely; without it the stated bound stands.
- **Observed on Neve's 7.0.0-31:** `/proc/sys/dev/tty/legacy_tiocsti` is `0` and `CONFIG_LEGACY_TIOCSTI is not set`. The 7.3 OEM kernel D14 installs is unmeasured.
- **Fix:** record the result and its pin in Constraints.
- **Evidence:** the command output above; record lines 204, 241–242.

F7 — LOW · design · `_lym/discussion/decision-record.md` D7 bound / D16 (lines 269, 465)
- **Summary:** the docs' host-side rule names only the operator's `git` and VS Code. Other host programs also run git over the hub's agent-written `.git/config` (`core.fsmonitor`, among others) outside lym: a git-aware shell prompt on `cd`, Dolphin's git plugin, Kate's git integration.
- **Fix:** D16 should state the rule as "no host program that runs git over the hub".

**Tool calls**
1. `legacy_tiocsti` sysctl and kernel config: no fact about the pseudo-terminal bound's `TIOCSTI` reach was in context.
2. Search of `internal/slackengine` for git or board reads: to check whether the relay runs git over agent-written repos. Nothing found.
3. Search of `internal/hibernate*`: to check D13's "pauses every session as today" claim. The manifest did not cover hibernate.
4. Search of `internal/reedengine` and `internal/reedcli` for tmux-path resolution: to see where the host attach takes its tmux binary.
5. `internal/reedcli/attach.go` `attachCmd`: to confirm today's attach resolves its hub from the cwd and runs the configured tmux (F2).
6. `internal/hibernatecli/doc.go` and `deps.go` `PauseHub`: to confirm hibernate's pause is per-hub (held).
