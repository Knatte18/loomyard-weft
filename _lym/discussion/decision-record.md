## Goal

A farm starts and updates its own farm server, and senders stop deploying to it

Takes: From peer-join-and-roles: the role, the release push over the link and the policy file. From peer-carried-farm-runs: farm connections that need no pairing and no sender's login.
Delivers: D7: whole, with the loopback login to the farm user, the policy's senders and their hubs, the lease's check of those hubs, the failed release record, and the peer service's own restart on another build.
D14: lym gate farm pair and lym gate farm start with --repin go, with the sender's deploy and swap back behind them; lym peer start lifts the refusal of a release; no message in the code names a removed verb.
D15: step 3, the peer setup script named as lacking while the farm user's lym is of an earlier build, and the three steps of the move in docs/gate-farm.md.
gate.farm.ssh loses its last reader here and leaves the template in farm-hub-one-switch.
Exports: The farm server's start, stop and release steps in lymnet/farmserve, called by the peer service's entry there and by internal/machinecli.
The failed release record in lymnet/peerengine, written by lymnet/peerservice and read by internal/peercli's list and start.

## Scope

The part changes these packages:

- lymnet/farmserve (about 420 changed lines)
- lymnet/peerservice (about 230 changed lines)
- lymnet/peerengine (about 230 changed lines)
- lymnet/farmlisten (about 40 changed lines)
- internal/farmlive (about 400 changed lines)
- internal/peercli (about 80 changed lines)
- internal/machinecli (about 40 changed lines)
- internal/gatecli (about 200 changed lines)
- tools/deploy (about 40 changed lines)
- docs (about 120 changed lines)
- pattern (about 20 changed lines)

## Decisions

### D7 — A farm starts and updates its own farm server

The farm's own peer service starts its farm server when the role has `--farm-for`, and keeps it running.
It stops the server when the role drops that half.
In own-user mode it uses the systemd user unit.
In farm-user mode it logs in to the farm user over the machine's own loopback sshd, with a key made for that alone.
No other machine's key reaches the farm user, and the key's line admits loopback addresses only.

The policy carries that key as an entry of its own, under which no lease is given.
It also lists the senders this machine farms for, each with the hubs its link names.
The lease check reads the role and those hubs.

A release arrives over the link and the peer service installs it.
The farm user's server takes it from the release share, as today.
When no farm server runs, or one that holds no run has neither taken nor refused the release within a bound,
the peer service puts it in through the login's `release-install`, which runs no `lym` there, and starts the server.
A server that waits for its active runs is never stopped for a release.
Nor is one that refused the release: it serves on, and `lym peer list` names the refusal.

When the server put in through the login fails to start, the farm stays down and nothing is swapped back.
The peer service records that release's serial as failed and puts it in no more.
`lym peer list` names the failed release and its cause, with two ways forward:
deploy a newer release, or mend a cause that lies on the machine and run `lym peer start`, which lifts the record.
A server that updates itself from the share keeps the fallback to its own previous binary that it has today.

Senders no longer deploy to a farm, and the swap back a sender does today goes with it.
A farm server takes its release key from its own machine and never from a caller.

A peer service restarts when the installed `lym` is another build than the one it runs, whatever put it there.
It first takes no new run and waits until no run it relays is active.
It then closes its farm connections and restarts.

Rationale: a sender that cannot log in to a farm could never start it.
Removing foreign logins to the farm user also removes the largest reach a peer has today.

### D14 — The new flow replaces the old verbs

| Today | After |
| --- | --- |
| `lym peer offer`, `lym peer approve`, the pairing code, pending offers | gone; `lym peer join` |
| `lym peer join <machine>`, the groundwork verb | links with a machine found on the local network; `lym peer list` names what each link lacks |
| `lym peer revoke` | `lym peer block` |
| `lym peer serve on`, `lym peer serve off` | the role in `lym peer join` |
| `lym gate farm pair`, `lym gate farm start` with `--repin` | gone; the peer services do both |
| `lym peer start` | repairs units and root scripts, and lifts D7's refusal of a release; grants nothing, and starts nothing before a join |

`lym peer list` shows this machine's role.
Per peer it shows the name, the peer's role, the kind of link, the relay when there is one, and the runs possible each way,
with the cause and way forward of each that is not.
It also shows each machine found on the local network and not linked, with `lym peer join <machine>` as the way forward.
A machine shows only while its lym runs; a linked peer that is away stays in the list as away.

### D15 — A machine paired today joins once

The new build reads no role from today's approvals.
A machine with approved peers and no join is not joined: it is not found, sends nothing and serves nothing,
and `lym peer list` and a gate call's refusal name `lym peer join`.

The move is one round, on each machine:

1. The operator installs the new `lym` there, since a peer service of the new build speaks to none of today's.
2. The operator runs `lym peer join`, with the role wanted.
   It drops today's approvals, their keys and their key lines, and restarts a running peer service through its unit.
   For a service that runs outside its unit it names the process to end.
3. On a farm with a farm user the operator runs the peer setup script the join prints.
   It installs the operator's `lym` for the farm user, with the new login.
   The join and `lym peer list` name the script as lacking while the farm user's `lym` is of an earlier build
   that no release over the share can replace.

The farm is down from the first machine's upgrade until both ends have joined.
Every later release travels over the links.

Rationale: the operator's decision (2026-12-23).
Few machines are paired, and one command on each costs less than code that reads two generations of records.

### Added after Discussion (parent, 2026-12-24): Drop the unused remote forwarding setting and boot id from the peer setup script

Decision: In `lymnet/peerengine/setup.go`, set `AllowTcpForwarding no` in the sshd drop-in, and drop the `boot=` line and the `boot` value of the setup record. Drop `netdirs.BootIDFile`, update the record `lymnet/peerengine/start_test.go` writes, and raise `PeerSetupRevision`. The setting stands above the `Match` block, so it also stops the operator's own `ssh -R` through that sshd: say so in `docs/gate-farm.md`.

Rationale: The arbiter of peer-carried-farm-runs left this out because it makes the operator run the root script again on each farm machine. The first deploy of the peer parts comes after this task, so changing the script here costs no extra run of it.

### Added after Discussion (parent, 2026-12-24): The move's steps end with a check that the farm server uses no swap

Decision: End the steps of the move in `docs/gate-farm.md` with a check for a farm machine with swap on: after one run, the server cgroup's `memory.swap.max` and `memory.swap.current` both read 0. This adds no code and no test.

Rationale: The tests of peer-carried-farm-runs use a stand-in swap table and cgroup directory, so only a check on a real machine shows it under the systemd unit, and the move is when a machine first serves that way.

## Constraints

- Today's `farmwire` has a keyed MAC and no encryption,
  so no connection of it may cross a network outside Tailscale or SSH.
  A proven connection between two peer services adds its own encryption (D3), and still crosses no other network.
- An unprivileged user namespace refuses the `noswap` mount option of tmpfs, so D13 cannot use it in own-user mode.
  Observed on Linux 7.3.0: `unshare -Urm` mounts a plain tmpfs and refuses one with `-o noswap`.
- `MemorySwapMax=` sets the cgroup's swap limit, systemd.resource-control(5), added in version 232.
  It needs the memory controller delegated to the user manager, observed on systemd 259 as `cpu memory pids`.
  `internal/proc/memorycap_linux.go` already caps local scopes this way.
  A cgroup is charged for the tmpfs pages its processes write, kernel cgroup-v2 documentation, section Memory.
- Each node of `tailscale status --json` holds a string `ID`, observed on tailscale 1.106.6.
  The recording in `lymnet/tailnet/testdata/status.json` was cut without it, so it gains the field.
- A farm in WSL already dials a sender's tailnet address,
  as `docs/gate-farm.md` describes under "Reaching the farm away from home".
- The port proxy hands a WSL distribution every connection from the Windows host's address,
  so no rule there may rest on a source address.
- `lymnet` imports no lym package, and its network layer never its farm layer.
  The peer service hands farm connections on through an interface.
- This design adds no check of being inside a tent.
- This design run starts no gate on another machine.
  Neither it nor the run that builds the design changes a peer, serve or farm setting on a real machine.

## Auto-mode assumptions

None.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - down-reason-points-to-list-without-cause (class consistency, severity MEDIUM, open in rounds 1)
  - failed-release-record-outlives-serving-farm (class design, severity MEDIUM, open in rounds 1)
  - sole-parsers-names-deleted-lacking-notice (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D7: the release flow in `internal/farmlive` covers a farm that updates its own server and one whose stopped server is updated and started.
  A release whose server fails to start is recorded as failed, named in `lym peer list` and not tried again until `lym peer start`.
- Review: D14 no refusal, note or way forward in the code names a removed verb.
  That includes creel's and the deploy tool's.
- Review: D15 `docs/gate-farm.md` gives the move of a machine paired today as the three steps of D15.
- D15: Neve and Septim each get the new `lym` and join, and a gate call from Neve then runs on Septim.
- D2: one tier 1 gate call passes in each direction the roles allow.
  One in a direction they do not allow is refused, naming the role.
