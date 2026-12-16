# Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer

`peer-ssh-entry-link` · Task · feature, farm, gate, testkit, pattern

Decision record: [Sketch](decision-peer-ssh-entry-link.md)

Depends on: [`peer-own-user-runner`](design-peer-own-user-runner.md), [`tent-gate-refused-account-grant`](design-tent-gate-refused-account-grant.md)

Filed from the Sketch `lym-peer-mesh`.

Takes: The decision record's D5 whole, except the step of the peer setup script that makes D8's status directory, which peer-watch-release-docs adds; D1's forced-command line removed by `revoke` on a sender and the forced command refusing a revoked peer; D4's policy directory, made by the peer setup script. It builds on peer-link-core's peer record and policy file and peer-own-user-runner's own-user server.
Delivers: `lym farm entry <peer>` serving `forward`, `port <origin>`, `start` and `packages <name>…` from `SSH_ORIGINAL_COMMAND` and refusing any other command with D5's way forward; the serving machine's peer setup script rendered from the D1 record, owning the farm user's `authorized_keys` with `restrict`, the forced command and `permitlisten` lines, the sshd drop-in with `AllowTcpForwarding remote`, the policy directory and the farm install's `lym`; the sender's start, forward and package-probe paths sending command words, the forward argument as `-R <port>:<listener host>:<listener port>`, the `port` ask before each forward, and the sender's farm setup script without sshd or `authorized_keys` steps. The own-user runner's outbound SSH sessions, one per hub the `hubs` command lists, with doubling backoff and a refresh at least once a minute; `lym peer link <peer>` relaying stdio to the hub's listener after the pairing preamble, with D5's refusals; `approve` writing the relay's line only for an own-user offer and `revoke` removing it. The listener holding one connection per live peer, judging each peer's forward. The `PATTERN-gate-farm` change.
Exports: `lym farm entry`, called by sshd through the forced command the peer setup script writes here; `lym peer link`, called by sshd through the forced command `approve` writes here; the peer setup script renderer, called by `lym peer approve` and `revoke` here; the command-word senders, called by `internal/gatecli` start, forward and probe paths here; the own-user outbound link, called by the own-user server peer-own-user-runner starts.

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
