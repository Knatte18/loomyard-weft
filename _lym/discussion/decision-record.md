## Goal

Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer

Takes: The decision record's D5 whole, except the step of the peer setup script that makes D8's status directory, which peer-watch-release-docs adds; D1's forced-command line removed by `revoke` on a sender and the forced command refusing a revoked peer; D4's policy directory, made by the peer setup script. It builds on peer-link-core's peer record and policy file and peer-own-user-runner's own-user server.
Delivers: `lym farm entry <peer>` serving `forward`, `port <origin>`, `start` and `packages <name>…` from `SSH_ORIGINAL_COMMAND` and refusing any other command with D5's way forward; the serving machine's peer setup script rendered from the D1 record, owning the farm user's `authorized_keys` with `restrict`, the forced command and `permitlisten` lines, the sshd drop-in with `AllowTcpForwarding remote`, the policy directory and the farm install's `lym`; the sender's start, forward and package-probe paths sending command words, the forward argument as `-R <port>:<listener host>:<listener port>`, the `port` ask before each forward, and the sender's farm setup script without sshd or `authorized_keys` steps. The own-user runner's outbound SSH sessions, one per hub the `hubs` command lists, with doubling backoff and a refresh at least once a minute; `lym peer link <peer>` relaying stdio to the hub's listener after the pairing preamble, with D5's refusals; `approve` writing the relay's line only for an own-user offer and `revoke` removing it. The listener holding one connection per live peer, judging each peer's forward. The `PATTERN-gate-farm` change.
Exports: `lym farm entry`, called by sshd through the forced command the peer setup script writes here; `lym peer link`, called by sshd through the forced command `approve` writes here; the peer setup script renderer, called by `lym peer approve` and `revoke` here; the command-word senders, called by `internal/gatecli` start, forward and probe paths here; the own-user outbound link, called by the own-user server peer-own-user-runner starts.

## Scope

The part changes these packages:

- internal/farmserve (about 1200 changed lines)
- cmd/lym (about 80 changed lines)
- internal/peerengine (about 550 changed lines)
- internal/peercli (about 450 changed lines)
- internal/gatecli (about 450 changed lines)
- internal/farmlisten (about 900 changed lines)
- internal/testkit/farmkit (about 150 changed lines)
- internal/farmwire (about 50 changed lines)
- pattern (about 30 changed lines)

## Decisions

### D5 — The sender dials the runner; an own-user runner dials out instead

Where the serving machine has a farm user, the sender logs in over SSH as the farm user with its key for that peer.
The serving machine's peer setup script, which `lym peer` there renders from the D1 record, owns the farm user's `authorized_keys` whole and the farm machine's sshd settings whole.
It authorizes each peer key the record holds with `restrict` and the forced command `lym farm entry <peer>` from the farm install, so the session names the peer,
and with `port-forwarding` and one `permitlisten="localhost:<port>"` for each loopback port the D1 record pins for that peer, so a remote forward binds those ports and no other.
The sender's reverse forward names no listen host, in the form `-R <port>:<listener host>:<listener port>`, so `ssh` sends the host name `localhost` and sshd matches it against `permitlisten="localhost:<port>"`;
the forward command in `internal/gatecli/farmssh.go`, which today builds its `-R` argument as `127.0.0.1:<port>:<host>:<port>`, changes to that form.
A sender of an earlier build still requests `127.0.0.1:<port>`, which sshd refuses before `lym farm entry` runs; its way forward is installing this build's `lym` on that sender, D9.
It writes the whole sshd drop-in of today's farm setup, with the port of the SSH destination this machine's offers name, D2, its root login, gateway ports and keepalive settings,
and `AllowTcpForwarding remote` added, so a login opens no local forward.
It also makes D4's policy directory, writes the policy file there from the D1 record, makes D8's status directory, and installs the operator's `lym` into the farm install;
later the server takes a new `lym` only as a signed release, D9, and refuses a bare binary.
`lym peer approve` and `revoke` on the serving machine rewrite it, and since only root writes the farm user's `authorized_keys` and the sshd settings, both name the operator's run of it as the way forward.
A sender's farm setup script keeps its other steps, its hubs' OS packages among them, and writes no sshd setting and no `authorized_keys` line any more; its steps that need the sshd port take it from `gate.farm.ssh`, which D3 matches against that destination.
`lym farm entry` refuses a peer D4's policy file does not approve, and otherwise serves the command word the session asks for in `SSH_ORIGINAL_COMMAND`:
`forward`, for which it prints the listener's ready line and holds while stdin stays open;
`port <origin>`, for which it prints the loopback port pinned for that hub of the peer, read from D4's policy file, since the entry runs only as the farm user, and refuses a hub D4 does not accept from the peer, naming `lym peer approve --hubs` on the serving machine;
`start`, for which it reads the hub's pairing on stdin and starts or reaches that peer's server;
and `packages <name>…`, for which it prints which of the named OS packages the machine lacks.
It refuses any other command, naming those command words as the way forward,
and for a sender of an earlier build, which sends a bash program, installing this build's `lym` on that sender, D9.
The sender's start, forward and package-probe paths in `internal/gatecli` send those command words in place of a bash program.
Under `gate.farm.transport: ssh` the listener asks `port` before each forward, forwards that port to itself and names it in the pairing's candidates.
A forward that sshd refuses has a down cause naming a run of the serving machine's peer setup script since the hub's acceptance as the way forward.
Two hubs of one sender that name the same origin share its pinned port, so one of them at a time holds its forward, and the other's down cause names that hub.
The server for that peer dials the sender's listener directly, or through the sender's reverse forward on that pinned port, and dials no other loopback port.
An own-user runner, D6, starts its own server and holds outbound SSH sessions to each sender it serves, with its key for that sender.
On the sender that key is authorized with `restrict` and the forced command `lym peer link <peer>`, which reads the hub the session asks for from `SSH_ORIGINAL_COMMAND`.
A session whose command is `hubs` gets, for a peer the sender's record approves, the sender's hubs whose `gate.farm.enabled` is on and whose `gate.farm.peers` names the peer;
the runner holds one session per such hub, and asks for the list again at each redial and at least once a minute.
For a hub, the relay refuses one whose `gate.farm.enabled` is off, one whose `gate.farm.peers` does not name the peer, and a peer the sender's record does not approve;
otherwise it starts that hub's listener as a gate call would and relays the session's stdio to the listener.
`lym peer link` refuses inside a tent, and unless sshd started it, with `SSH_ORIGINAL_COMMAND` and `SSH_CONNECTION` set;
a local caller of the operator's user that sets both gets only the hub's pairing, which that user's own files already hold.
Over the relay the server first receives the hub's pairing, its token included, then speaks `farmwire` as it would over TCP.
A runner whose session ends redials with doubling backoff, capped as the listener's SSH sessions are.
The listener holds one connection per live peer, judging the forward of each peer it reaches under `gate.farm.transport: ssh`.

Rationale: the operator ruled that the sender dials the runner and that a machine taking no inbound connection reaches its peers through its own outbound SSH session.
OSL46 takes none and can add no farm user, so its own session carries the link.
A forced command per peer key gives a farm user's server a peer identity no peer can forge, with no user per peer.

Bound: in both modes a peer's session runs only its forced command, which names the peer, in place of the command the client asks for;
`restrict` turns off port, agent and X11 forwarding, pty allocation and `~/.ssh/rc`.
A farm-user login, of an approved peer or of a revoked one whose key the peer setup script has not yet dropped,
can open a session that runs only its forced command, or a remote forward on its own pinned loopback ports and no other
(sshd(8), section AUTHORIZED_KEYS FILE FORMAT, for `restrict`, `command=`, `permitlisten` and `SSH_ORIGINAL_COMMAND`).
The sshd(8) `permitlisten` entry, read in OpenSSH_10.2p1, says `ssh` sends the host name `localhost` when no listen host was given, and that this name is treated differently from the explicit addresses `127.0.0.1` and `::1`;
under the drop-in's `GatewayPorts no`, sshd binds every remote forward to the loopback address, available to the local host only (sshd_config(5), `GatewayPorts`), where the server dials it.
The relay reaches only a listener of a hub that is on and names that peer, for a peer the sender approves.
`lym peer approve` on a sender writes the relay's line into the operator's `authorized_keys` only for a peer whose offer names own-user mode, D2.
`lym peer serve on --own-user` on a machine whose offers named another mode says that each sender needs a new offer, whose `approve` replaces the peer's entry and its mode;
until then the sender's sshd refuses the runner's login, and the runner's down cause names the same way forward.

### Added after Discussion (arbiter, 2026-12-15): OSL46's user-namespace settings stay unchecked; the start probe decides

Decision: D6 accepts the gap that OSL46 may serve no peer in own-user mode: the record asks for no measurement on OSL46 before the plan. The design does not rest on OSL46's settings. Own-user mode's start probe, D6, is the real runner-namespace start, so it meets kernel.unprivileged_userns_clone, kernel.apparmor_restrict_unprivileged_userns, a missing subordinate range and a missing newuidmap/newgidmap alike. It refuses own-user mode where any of them blocks the start, names each as what to check, and never runs a peer's run unmasked. Keep both Open risks lines on OSL46 (user namespaces; subordinate ranges and the uidmap package) as they stand. No reviewer re-raises the unchecked OSL46 settings as a finding, and the D6 acceptance criterion's probe-refusal rows are the proof.

Rationale: The board entry's operator decision (2026-12-15) says OSL46 can serve peers with no user added, and makes it no condition that OSL46 does serve. No run agent can read OSL46's settings from Neve. A probe that refuses safely keeps every bound of D6 true whatever those settings are, so the only cost of the gap is that OSL46 may serve no peer until its operator changes them, which the Open risks lines already state. Ruling finding F14 (osl46-userns-settings-unchecked).

### Added after Discussion (parent, 2026-12-15): OSL46 user-namespace check is an accepted gap

Decision: F14: accept the gap that OSL46 may serve no peer in own-user mode; keep the Open risks line. No probe of OSL46's userns settings is part of this task.

Rationale: Operator, 2026-12-15 (task body, Decided section): OSL46 serving is a later decision and need not be settled now; the Open risks line already records the doubt.

### Added after Discussion (parent, 2026-12-16): F2: PATTERN-test-isolation stays

Decision: PATTERN-test-isolation stays as it is. Card 4 drops its edit of the background's rule and the part of TestFarmPair's step that starts a farm server; the step checks only what lym gate farm start sends through the stand-in, and the started server stays with card 1's test under lymbin.StartFarm.

Rationale: The narrower reading: no PATTERN change in a task already too large, and one broad test of the server is enough.

### Added after Discussion (parent, 2026-12-16): F9: an own-user runner serves no sender that also has a farm user

Decision: Added to D5: an own-user runner serves no sender whose offer logs in as the farm user. The plan's shared decision and card 12 stay; no second destination on the offer.

Rationale: The narrower reading: the task is already too large, and a second offer destination is new scope; file it as a note if a machine needs both.

## Constraints

- Placement facts stay in `internal/farmcore/`, which runs no git and no I/O and is tested as table rows.
- `PATTERN-gate-farm` holds for every peer run; D5's relay carries `farmwire` and nothing else; D6's own-user mode changes the farm-user clause, see `## PATTERN changes`.
- `PATTERN-lym-release` holds unchanged: a machine installs only a verified, newer release, probed first; D9 adds no channel.
- `PATTERN-lym-files`: the D1 record and its port range, D4's policy file, D6's own-user directories and their mount points, and D8's status directories are named by `lymdirs`;
  keys for peers live in the credential dir.
- `PATTERN-config-layers`: `gate.farm.peers` is a new key; `gate.farm.ssh` keeps its meaning, so no reinterpretation ships. The D1 record is a record set by verbs, as `slack-peers.json` is, not a config layer.
- `PATTERN-cli-cobra`: `lym peer` is one cobra subtree under the root; `lym farm watch` and `lym farm entry` join the farm modes.
- `PATTERN-agent-addressing`: D2's mail goes orch to orch over the Slack relay.
- `PATTERN-refusal-way-forward`: every refusal D1 to D7 add names its way forward.

## Auto-mode assumptions

- One farm user per serving machine, shared by its peers, each peer's session held to a forced command naming it and its remote forwards to its pinned ports (D5, D6).
- A hub on today's farm runs there again only after both machines approve each other, once (D3).
- Hubs named to a server by origin repository; a peer's slot cap defaults to 1 (D4).
- The own-user link is a forced-command stdio relay (D5).
- Keep-off has no fallback here for a tier that may leave the machine (D7).
- Own-user isolation is a subordinate id and a mount namespace masking the serving user's home, not tenter (D6).

## Open risks

- D5 reads the operator's link ruling as covering the sender role, and makes an own-user runner that takes no inbound connection dial its senders over its own outbound SSH session.
  The ruling names the reverse forward of `gate.farm.transport: ssh`, which fits a sender; for the parent: does OSL46 serving over its own outbound session to each sender meet the ruling?

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - lacking-packages-test-removed-no-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: a tier1 farmkit test pins that an own-user runner reaching the sender over the `lym peer link` relay takes and finishes a run, that the relay refuses a hub that does not name that peer,
  and that a revoke on the sender removes the relay's line from its `authorized_keys`.
  It also pins that a farm-user run takes and finishes a run through `lym farm entry`, driven with `SSH_ORIGINAL_COMMAND` set for `start` and `packages` over the direct transport,
  that `forward` prints the listener's ready line and holds while stdin stays open, and that the entry refuses any other command;
  `internal/testkit/farmkit` holds no sshd and no forward, so the reverse forward and sshd's denial of a pty, a local forward or an unpinned remote forward rest on D5's sshd(8) citation.

## PATTERN changes

- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the caller's tree, excludes, builds, toolchain, deps, settings travel; RAM, loopback only, no `/run`, no vsock, no root; forced-command logins; home masked; own-user: subuids.
