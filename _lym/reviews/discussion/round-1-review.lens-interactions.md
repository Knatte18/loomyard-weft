```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked every pair of decisions that act on the same state, then checked the acceptance criteria and constraints against the decisions they touch.

**Pairs checked**
- D2 × D3 × D7, turning the area on over a live hub (host server, dobby, creel daemon already running): **broken** (F1)
- D2/D8 × D7 × D3, turning it off (area file removed) while in-area processes live: **broken** (F2)
- D3 × D4, inside test against the static filter and scope naming: held
- D3 × D5, supervisor socket file grant against a supervisor restart: held (restart is stop then start)
- D3 × D6, server environment against `update-environment` and the attach allow list: held
- D3 × D8, inside test against the cross-hub refusal, survivors and orphans: held
- D3 record × D9 `kill-scope`/`cap-memory`: **broken** (F4)
- D3 subreaper × D9 ancestry × D12 relay as the supervisor's child: held
- D3 `lym area stop` × D12 relay (no runproc record) and D13 window processes in the supervisor scope: held
- D5 bus refusal × D9 rerouted entry points: **broken** (F3)
- D5 creel root × D8 per-hub directories × D6 make-socket right in the hub's own directory: held
- D5 daily time refresh × lymtemp `Root.Sweep` (unprefixed entries): held
- D6 temp root and `TMUX_TMPDIR` × D2's host-input list × D5 "other hubs' tmux sockets granted nowhere": held
- D6 read/exec grants × D2 write-grant refusal list: **broken** (F7)
- D6 rename rule × D13 deploy × D8 binary-replaced poll: **broken** (F5)
- D6 attach × D7 exemption × D13 `window` (Konsole runs `lym reed attach`): held
- D6 attach-scope × D9 refusal of attach scopes: held
- D7 exemptions × D12 relay × D13 `place-window` and `deploy`: held as stated
- D8 registry × D2 `shortname`/`repository` × D13 deploy URL: held
- D8 machine record × D6 hub-directory grant and shared lock: held
- D10 × D2 marketplace refusal and read list: held
- D11 `GIT_CONFIG_COUNT` × D3 server environment: unclear (F8)
- D12 area state directory × D6 read grant on `slack/` only: held
- D13 × D14 Stage 1 without D13's verbs × D16 host-side rule: **broken** (F6)
- D15 × D3 kernel check: held
- Acceptance tiers × PATTERN-test-speed: **broken** (F9)
- D12 criterion × D12 placement: **broken** (F10)
- Constraint "tmux keeps the pane in the server's cgroup" × D3 inside test: held

**Findings**

F1 — BLOCKING, design, `decision-record.md` D2/D3/D7
Summary: turning the area on over a live hub leaves the host tmux server, dobby and creel daemon running outside the area, and they go on launching agents there.
- D7 checks only at a verb's root pre-run (lines 254–259).
- D3's spawn-site refusals cover only new spawns (lines 130–131).
- `lym area start` checks only the kernel, the file and the supervisor (lines 75–83). Nothing checks for or ends a host server at `/tmp/tmux-<uid>/<ServerName>`.
- A host dobby already past pre-run keeps opening panes in that server.
- The host creel daemon holds `daemon.lock` in the hub's scratch `StateDir` (`internal/hubgeom/creelgeom.go` `CreelGeometry`, `LockPath`). So the in-area daemon cannot take the lock, and mail goes to the host server's panes.
- This contradicts the Goal (lines 5–7, 15).

Fix: `lym area start` refuses while any of the hub's host processes or its host tmux server lives, naming the way forward (stop them first), and add a criterion for it.

F2 — MEDIUM, design, D2/D8 (lines 304–305) × D7 × D3
Summary: removing the area file lifts D7 and the spawn-site refusals at once, even while the area's processes live, and no bound is stated.
- D8 says such a hub "works as it does today with no extra verb".
- Host `lym reed attach` would then derive the `/tmp/tmux-<uid>` socket and boot a second server outside the area.
- Host dobby spawns become allowed beside the in-area one.
- Host lym and git read hub config, `.git/config` and hooks that agents wrote. That is the persistence exit the Goal closes, and D16 does not list it as a non-claim.

Fix: turning the area off requires `lym area stop` first (registry readers and D7 keep the hub refused while a scope of the area lives), and D16 states that hub state agents wrote runs on the host once the area is off.

F3 — MEDIUM, design, D9 × D3/D5
Summary: D9 reroutes only `CapProcessMemory` and `RunMemoryCapped`. Every gate run goes through `proc.RunScopedVia` (`internal/gaterun/child.go:93`).
- Its host probe runs `systemd-run` (`internal/proc/memorycap_linux.go` `probeMemoryScope`), which fails because the bus is refused.
- A limit above 0 then falls to a per-process `RLIMIT_DATA` limit.
- A limit of 0 runs in place, with no low CPU weight.
- `MemoryCapCoversTree` turns false (`memorycap.go:93-97`), so callers run capped commands one at a time.
- D3 also leaves `XDG_RUNTIME_DIR`, which `namesUserBus` reads.

None of this is stated. Fix: route `RunScopedVia` through the supervisor verb too (kind `run`), or state the degradation as a bound, and add a criterion either way.

F4 — MEDIUM, design, D9 bound (lines 331–336) × D3 record (line 74)
Summary: `kill-scope` accepts "a scope the record lists", and D3's record lists the area's own supervisor scope and every attach scope.
- Any area process can therefore kill the supervisor, launcher and relay, or an operator's attach client. Landlock's signal scope otherwise denies all of that.
- `cap-memory` accepts any filtered pid in the supervisor's scope, which includes the tmux server and launcher. An agent can move them into a pane scope with a tiny `MemoryMax`.
- D9's bound ("sets only those properties and starts no process") does not cover either.

Fix: limit `kill-scope` to pane and run scopes, limit `cap-memory`'s pid to a pane's process or a held run child, and state the bound.

F5 — MEDIUM, design, D6 (lines 189, 193–194) × D13 deploy × D8 binary-replaced poll (lines 310–312)
Summary: D6 grants "the installed `lym`" read and execute without saying file or directory.
- `tools/deploy` installs by `os.Rename` into the Go bin directory (`tools/deploy/main.go:178`), which creates a new inode.
- With a file grant, every `lym area deploy` leaves the new binary unexecutable inside the area until a restart.
- D8 meanwhile has in-area daemons exit on the binary-replaced poll and be started again from that binary.
- D6's own rename rule should place this grant on the install directory, and D2's host-input check should then cover that directory.

F6 — MEDIUM, design, D14 (lines 433–435) × D13 × D16 (line 465) × D7
Summary: in Stage 1, D13's deploy routing is absent, so the Land row runs `landing.deploy` inside the area.
- The installed `lym` is unwritable there (D2, D6), so every landing ends Stuck with "deploy failed" (`internal/battenshed/land.go` `pullAndDeploy`).
- D14's "deploys by hand from a host shell" contradicts D16's rule that the operator runs lym and git over the hub only from the hub's server.
- It also contradicts D7's and D13's rationale against host-run area code from the hub.

Fix: state the Land row's Stage 1 behaviour and a hand route through a clone outside the hub.

F7 — MEDIUM, consistency, D2 (lines 58–63) × D6 (lines 189–198)
Summary: D2's list of host inputs that no write grant may touch leaves out inputs that D6 grants read or execute to code the host runs:
- the Claude Code launcher and versions
- `~/.gitconfig`
- `~/.config/git`
- `~/.config/lym/machine.json`

So an area file `write` row on `~/.gitconfig` passes D2 and lets an agent plant an alias or hook that the host's git runs. Fix: D2's list includes every read or execute grant D6 makes outside the hub.

F8 — LOW, consistency, D11 (line 360) × D3 (lines 100–102) and D3 criterion (line 541)
Summary: D11 puts the `GIT_CONFIG_COUNT` credential-helper entries in "the area's launch environment". D3's server environment sets only `TMPDIR` through `GOMODCACHE`, and the D3 criterion pins that environment. Neither says where the `GIT_CONFIG_*` entries are set (the server environment or each launch line), or that reed's scrub keeps them.

F9 — LOW, consistency, Acceptance criteria (lines 540, 555, 571, 591–592) × PATTERN-test-speed
Summary: several criteria marked `tier1` need more than `tier1` has:
- These need a tmux server, which `tier1` lacks: "lym in a pane finds itself inside" (D3), "reachable from a pane" (D5), and "`lym reed attach` run" (D7). They belong in `tier2`.
- The D13 `window` criteria open Konsole and place a window, which needs a desktop: `tier3`, or a stated stand-in.

F10 — LOW, consistency, D12 criterion (line 588) × D12 (lines 385–387)
Summary: the criterion links `relay.log` and the hub's slack directory to an outside file. D12 moves both into the area state directory, which is unwritable inside, so the attack it tests is no longer possible. The forwarding file is the area-written input D12 says is read under D3's symlink rule, and it has no criterion.

**Tool calls**
- `tools/deploy/main.go` (install path and rename) and the `internal/hibernateengine` docs (scope of a hibernate request): the manifest had neither deploy's install mechanics nor what the hibernate verb pauses.
