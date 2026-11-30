# Add the gate farm core: lymfarm, farmwire, pairing and the hub listener

This is the first part of a gate farm: a second machine (Windows with WSL2) that is to run a hub's test tiers.
A farm server can now pair with a hub, dial it and hold an authenticated connection.
No tier run is sent to the farm yet.

## What changes

- `cmd/lymfarm` is a second program, the farm server, built with `CGO_ENABLED=0`.
  Its one mode, `lymfarm serve`, takes a lock in its install directory before anything else,
  then reads a pairing on stdin and holds one connection to each paired caller, redialling with a 1 s to 30 s backoff.
- `tools/deploy` builds and installs `lymfarm` before `lym`, in both production and `-dev` mode.
- `lym gate farm pair` creates the hub's farm token, keeps a copy of `lymfarm` under its SHA-256,
  writes `gate.farm.listen`, starts the listener and prints one PowerShell command for the farm machine.
  That command writes a start script, creates a desktop shortcut and runs it.
- `lym gate farm listen` serves the farm, and `lym gate status` gains a `farm` object.
- New keys: `gate.farm.enabled` (hub file only, default false) and `gate.farm.listen` (takes a machine override).
- `internal/farmwire` is the protocol, `internal/farmserve` the farm side and `internal/farmlisten` the caller side.
- The tier attempt's machinery moves from `internal/gatecli` to the new `internal/gaterun`,
  so `lym` and the farm server can share it: tied child, CPU watchdog, memory guard, process cap, memory cap lines,
  prebuilt `lym` and stray-file check.
  Each attempt of `lym gate test` now goes through an `executor` seam, which has only its local form.
  The move is intended to leave `lym gate test` behaving as before.
- `internal/lymdirs` names the farm's paths, `internal/runproc` gains a `farm-listener` role
  that a subject's process end spares, and `internal/selfexec` finds `lymfarm` beside `lym`.
- `PATTERN-cli-cobra`, `PATTERN-test-isolation`, `PATTERN-daemon-wakeups` and `PATTERN-sole-parsers` are updated.
- The Landlock probe under `docs/research/platform` makes its temp directory through `internal/lymtemp`.

## What does not work yet

- Nothing installs `lymfarm` on the farm machine.
  The start script execs `/var/lib/lymfarm/lymfarm`, so the binary has to be copied there by hand.
- A second start of a running server does not hand over its pairing.
  It exits 3, naming the server's pid and the `kill` step.

## Design decisions

- The farm server is its own program with no cobra tree, not a `lym` subcommand.
- The farm always dials out, and the caller never connects into it, so WSL2 on NAT needs no portproxy or firewall rule.
- Both ends prove the token by HMAC-SHA256 over a role label and both challenges.
  Every later frame is authenticated under a per-direction session key.
  The stream is not encrypted.
- Anyone holding the token can run commands on the farm machine once runs are sent there.
  The token passes once through the pasted command, which PowerShell history may keep.
- The handshake, the frame layout, the frame type numbers and the messages in `farmwire` are frozen:
  later builds must not change their shape.
- `pair` writes a wildcard address with a kernel-chosen port, never a host name or one LAN address.
  The listener therefore answers on every interface.
- The listener sends its current candidate addresses on each connect, and the server stores them.
- A listener counts as live only while it holds its lock.
  `pair` replaces one that serves another address or token.

## To check

Not run:

- The pasted PowerShell command, the desktop shortcut and everything else on the Windows side.
- A pairing between two real machines, including name resolution of the caller from inside WSL2.
  A caller whose address changed while the farm was down, and whose host name does not resolve,
  stays unreachable until a new pairing.
- A night idle and a wake from sleep with a connected farm.
- The listener lock probe on Windows.
- How long a detached listener takes to record itself on a loaded machine; `pair` waits up to 30 s.

To confirm by hand:

- A received candidate list is stored, and an empty or malformed one is ignored
  (`internal/farmserve/dial.go`, covered in `internal/farmserve/serve_test.go`).
- Each frame type keeps its wire number
  (`internal/farmwire/messages.go`, pinned by `TestDecodePairing/FrameTypeValues` in `internal/farmwire/pairing_test.go`).
- `listen` refuses a short token (`internal/gatecli/farm.go`, `readFarmToken` in `internal/gatecli/pair.go`).
- A listener counts as live only while its lock is held, whatever process has the recorded pid
  (`internal/gatecli/farm.go`).
- `pair` replaces a live listener once the token has changed (`internal/gatecli/pair.go`).
- `pair` fails when the listener it started cannot bind, exits or records nothing
  (`awaitFarmListener` in `internal/gatecli/pair.go`); no test reaches this.
- The printed command carries the hub's token, digest, port and start script path
  (`internal/gatecli/pair_integration_linux_test.go`).
- The desktop shortcut gets `wsl.exe` as its target and the rest of the command line as its arguments
  (`internal/gatecli/farm_test.go`).

## Merge danger

**Door:** two-way
**Blast radius:** lym

Every `lym gate test` runs through the moved code.
`tools/deploy` stops at the first failure and builds `lymfarm` first,
so a failing `lymfarm` build or install blocks every `lym` deploy, production and `-dev`.

Before a revert, on each machine that ran `lym gate farm pair`:

- Stop the listener by hand.
  It is a detached process that a revert leaves running, by default on every interface.
- Unset `gate.farm.listen` in the machine override, with `lym config gate --layer machine --unset farm.listen`.
  The reverted loader refuses that unknown key there.
  `gate.farm.enabled` in the hub file only draws a warning.
