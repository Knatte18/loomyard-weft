# Relevant files

- `docs/research/platform/landlock-abi9-kernel-2026-11-30.md` — the ABI 9 study: the right's semantics, the kernel routes and its decision-by-decision verdict on the old records
- `docs/research/platform/landlock-resolve-unix-probe/main.go` — the ABI 9 probe: a one-thread ruleset granting the right on one socket file, with the right defined as a local constant
- `docs/research/platform/landlock-area-2026-11-23.md` — the measured ABI 8 ruleset, its scopes and the paths an agent session needs
- `docs/research/platform/sandbox-without-new-kernel-2026-11-23.md` — the TSYNC and no_new_privs measurements the launcher's order rests on
- `internal/creelengine/peer_linux.go` `peerPID` — reads `SO_PEERCRED`, which names the client again under Landlock; the pidfd liveness check joins it
- `internal/creelengine/geometry.go` `SocketName` — today's `creel-<shortname>-<h>.sock` name, which moves into a per-hub directory under the creel root
- `internal/hubgeom/creelgeom.go` `CreelGeometry` — derives every creel socket path from the caller's temp root, which inside an area is the area root
- `internal/creelcli/hubdirectory.go` — cross-hub geometry and the outbound worker's spawn of another hub's daemon
- `internal/hubregistry/hubregistry.go` `Entry`, `Lookup` — the machine record `hubs.json` beside `hubs.lock`, whose entry holds only hub path, shortname and time
- `internal/proc/processscope.go` `CapProcessMemory` — the pane cap's scope over `busctl`, which D9 routes through the supervisor inside an area
- `internal/proc/memorycap.go` `RunMemoryCapped` — the run cap's `systemd-run` scope with its `RLIMIT_DATA` fallback
- `internal/reedengine/panememory.go` — the pane memory cap at launch, warning and running uncapped on failure
- `internal/reedengine/server.go` `ServerName` — the hub key and tmux `-L` label
- `internal/termwindow/termwindow.go` — Konsole started with `--separate`, which the window verb carries
- `internal/kwinplace/child.go` `Spawn` — the detached `place-window` child the window verb starts
- `internal/runproc/record.go` `HubOwner` — the relay's self-registration owner the supervisor turns off
- `pattern/PATTERN-lym-files.md` — the temp root and the creel socket's place directly in it
- `pattern/PATTERN-test-speed.md` — tiers and the rule that a skip names a missing prerequisite
