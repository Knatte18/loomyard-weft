# Peer logins over SSH: farm entry, peer setup script, link relay

A peer now reaches a machine through a forced SSH command that names the peer, in place of a bash program the sender writes.
Two logins carry it.
A sender logs in as the farm user, where `lym farm entry <peer>` serves its request.
An own-user runner, which takes no inbound connection, dials the sender over its own outbound session, where `lym peer link <peer>` relays to a hub's listener.

## What changes

- `lym farm entry <peer>` (`internal/farmserve/entry.go`) serves the command word in `SSH_ORIGINAL_COMMAND`:
  - `forward` prints the listener's ready line and holds while stdin stays open.
  - `port <origin>` prints the loopback port the policy pins for that hub of the peer, and refuses a hub the policy does not accept, naming `lym peer approve --hubs`.
  - `start` reads the handoff on stdin and starts or reaches that peer's server; it refuses a pairing that names another peer.
  - `packages <name>…` prints the named OS packages the machine lacks, read from the dpkg status file.
  - Any other command, and any peer the policy file does not approve, is refused with the served words as the way forward.
    A sender of an earlier build sends a bash program; its way forward is to install this build's `lym`.
- The peer setup script (`internal/peerengine/setup.go`) is rendered from the peer record by `approve`, `revoke` and a new offer destination, and run by the operator as root.
  It owns the farm user's `authorized_keys` whole: each peer key gets `restrict`, `port-forwarding`, one `permitlisten="localhost:<port>"` per pinned port, and the forced command `lym farm entry <peer>`.
  It owns the sshd drop-in whole, now with `AllowTcpForwarding remote` and `AllowStreamLocalForwarding no`.
  It also makes the policy directory, writes the policy file, and installs the operator's `lym` as the farm server under the server's lock.
  It writes the policy only after the script, so a failed script leaves the policy untouched.
- The sender's start, forward and package-probe paths (`internal/gatecli/farmssh.go`) send those command words.
  The reverse forward is `-R <port>:<listener host>:<listener port>` with no listen host, so `ssh` sends `localhost` and sshd matches it against `permitlisten`.
  The listener asks `port` before each forward and names the forwarded port in the pairing's candidates.
  A failed port ask keeps the recorded forward port.
  A forward that sshd refuses has a down cause naming a run of the peer setup script as the way forward.
- The sender's farm setup script keeps its other steps and writes no sshd setting and no `authorized_keys` line.
- `lym peer link <peer>` (`internal/peercli/link.go`, `internal/gatecli/farmlink.go`) answers `hubs` with the live hubs whose `gate.farm.enabled` is on and whose `gate.farm.peers` names the peer.
  A short name that more than one live hub holds is not listed and is refused by `hub`.
  `hub <shortname>` starts that hub's listener, writes the hub's pairing as one JSON line, then relays stdio to the listener.
  It refuses inside a tent, without `SSH_ORIGINAL_COMMAND` and `SSH_CONNECTION` both set, for a peer the record does not approve, and for a hub that is off or does not name the peer.
- `approve` writes the relay's forced-command line into the operator's `authorized_keys` only for an own-user offer; `revoke` removes it (`internal/peerengine/linkline.go`).
  A repeated `revoke` finishes a line removal that failed the first time.
- An own-user server (`internal/farmserve/link.go`) holds one outbound SSH session per hub each sender lists, with doubling backoff.
  It asks for the hub list again at each redial and at least once a minute.
- The listener (`internal/farmlisten`) holds one connection per live peer and judges the forward of each peer it reaches under `gate.farm.transport: ssh`.
  Two hubs of one sender that name the same origin share its pinned port; one at a time holds the forward, and the other's down cause names that hub.
- The server dials the sender's listener directly, or through the reverse forward on that pinned port, and refuses to dial an unpinned loopback address before it connects.
- `PATTERN-gate-farm` and its background, `PATTERN-lym-release`, `PATTERN-lym-files`, `PATTERN-cli-cobra`, `PATTERN-daemon-wakeups` and `docs/gate-farm.md` are updated to match.

## Design decisions

- A forced command per peer key gives the farm user's server a peer identity no peer can forge, with no user per peer.
- `restrict` turns off port, agent and X11 forwarding, pty allocation and `~/.ssh/rc`.
  A peer's key can run only its forced command or a remote forward on its own pinned ports, and `GatewayPorts no` binds that forward to loopback.
- Revoking a peer takes effect at once, since the forced command reads the policy; its key line leaves the farm user's `authorized_keys` when the operator runs the rewritten script.
- An own-user runner serves no sender whose offer logs in as the farm user; a machine that needs both is left to a later change.
- OSL46's user-namespace settings stay unchecked.
  Own-user mode's start probe refuses where a namespace setting blocks the start, so OSL46 may serve no peer until its operator changes them.

## Tests

- `internal/testkit/farmkit` and `internal/gatecli/farmlink_integration_linux_test.go` pin that an own-user runner reaching the sender over the `lym peer link` relay takes and finishes a run.
  They also pin that the relay refuses a hub that does not name the peer, and that `revoke` removes the relay's line from `authorized_keys`.
- `internal/farmserve/entry_integration_linux_test.go` pins that a farm-user run takes and finishes a run through `lym farm entry`, with `SSH_ORIGINAL_COMMAND` set for `start` and `packages`.
  It also pins that `forward` prints the listener's ready line and holds while stdin stays open, and that the entry refuses any other command.
- A table test pins `missingPackages` in `internal/farmserve/entry.go`, and it replaces the old lacking-packages case of the package-probe test.

## Check by hand

Not run: sshd.
`internal/testkit/farmkit` holds no sshd and no forward, so these rest on sshd(8) and need a real login:

- The reverse forward matching `permitlisten="localhost:<port>"`, and sshd refusing a pty, a local forward, and an unpinned remote forward.
- The peer setup script run as root on a farm machine: `sshd -t`, the restart, and the final listen check.
- An own-user runner reaching a sender through the `lym peer link` forced command on a real machine.
- The `missingPackages` table test replaces the removed package-probe row `APackageDpkgDoesNotKnowIsLacking`; confirm it asserts the same lacking-name case.

## Merge danger

A sender of an earlier build sends a bash program and requests `127.0.0.1:<port>`, which the entry and sshd refuse;
each machine that logs in to a farm user needs this build's `lym` and a run of the rewritten peer setup script.
The script runs as root and rewrites the farm user's `authorized_keys` and the sshd drop-in whole, so a defect in it reaches the machine's sshd.

**Door:** two-way
**Blast radius:** sshd
