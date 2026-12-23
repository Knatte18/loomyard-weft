# One opt-in per machine for peer gate runs

## Goal

An operator opts a machine in once, with one command that names no other machine.
Opted-in machines then find each other, on the tailnet and on the local network, and `lym peer list` shows them by name.
They exchange gate runs in every direction their roles allow, over Tailscale, over SSH on the LAN,
or through a machine that reaches both.
No machine needs an approval per pair, a carried token or a machine name in a hub's config.

In this record a **sender** is a machine whose hubs send tier runs, and a **farm** is a machine that runs them.
One machine may be both.

## Scope

In:

- The opt-in verb, the machine's role, and the verbs it replaces.
- Finding and learning peers on a tailnet, WSL distributions included.
- Finding opted-in machines on the local network.
- Linking two machines over SSH, whichever of them can log in to the other.
- Reaching a machine through one that is linked with both.
- One way to carry gate runs, releases and mail between two machines over any kind of link.
- The hub's switch, and the config keys it makes needless.
- Swap on an ordinary machine that serves as a farm.
- The one step that moves a machine paired today.
- A live trial on real machines, described here and run later by the operator.

Out:

- How a run is confined on the farm, what a run sends, and how placement weighs machines.
- Farm faults and build skew handling, which the board entry `farm-faults-are-infra-faults` owns.
- A route through more than one machine.
- Reading today's approvals as a role, and swapping a failed release back.

## Decisions

### D1 — One verb opts a machine in, and its role is set then or later

`lym peer join` opts this machine in. With no flag it links the machine and gives it no role:
its links carry releases and mail alone, and it neither sends nor runs anything for a peer.
The operator sets or changes the role at any time by running the verb again with flags:

- `--send`: this machine's hubs may send tier runs to farms.
- `--farm-for all` or `--farm-for <machine>,…`: this machine runs tier runs for every linked sender,
  or for the named ones alone.
- `--relay`: this machine carries traffic between its peers that cannot reach each other, see D18.
- `--slots <count>`: the run slots this machine offers, see D9.
- `--trust-orch <machine>,…`: see D10.
- `--own-user`: serve as the operator's own user, on a machine whose mode is another or not recorded.

`lym peer join <machine>` links with a machine found on the local network (D17),
and `lym peer join --ssh <destination>` with one at an address the operator gives (D5).
Neither is needed between two machines on the operator's tailnet.

A later join changes only what its flags name; `--send=false`, `--farm-for none` and `--relay=false` drop a part of the role.
`--farm-for` and `--trust-orch` each replace their whole list, and `--trust-orch none` empties it.
The join shows the names a list drops before the yes.
A machine left with neither half stays joined, and its links carry releases and mail alone.
A machine named in `--farm-for` or `--trust-orch` is one already linked, or found and shown in that same join.
The name binds to that machine's key, so no other machine gains by claiming the name.

The verb does all that `lym peer start` does today, shows the role and what it grants, and takes one yes at a terminal.
It refuses with no terminal and under a lym strand, and the shell guard's peer grant row names it.

`lym peer leave` opts out.
It ends every link, forgets this machine's peers and removes their key lines.
It stops the peer service and the farm server and disables their units.
Neither a boot nor `lym machine start` then brings them back.
Blocks and kept-off rows stay.
Until a machine joins, its peer service does not run, so it is not found and it sends and serves nothing.

Rationale: the role answers both "does my code leave" and "whose code runs here" while the operator is present.
Bound: a join lets in only the peers D3 and D5 admit, for the halves the role names.
What runs for a peer stays inside the farm's existing sandbox.

### D2 — Each machine enforces its own half of the role

A run goes from S to F only when all of these hold:

- S joined with `--send`, and the hub's `gate.farm.enabled` is true.
- F joined with `--farm-for` covering S.
- Neither machine blocks the other (D8), and F does not keep the hub's language row off.

S checks its half when it places a run, and F checks its half at every lease.
Each side names its role in the link, so a refusal on S names the missing half and the machine to change it on.
`lym machine start` and every other start of a farm server go by the role, and a send-only machine runs none.

Rationale: a machine that trusts only its own record cannot be talked into serving.
Which machine sends, farms or relays is the operator's setup, and lym holds no default for it.

### D3 — A tailnet peer is learned from the tailnet's own word

An opted-in machine finds the opted-in, online, untagged machines of its own tailnet user.
It links with each without asking.
It learns a peer's name and key only over a connection whose far address its own tailnet status lists for such a node.
It records the peer with that node's stable id, the `ID` field of `tailscale status --json`.

- Every later connection proves the recorded key.
  The two sides exchange fresh ephemeral X25519 shares.
  Each side signs these with its key for that peer, under a fixed label of this protocol:
  both shares, both machine names as this connection states them, both public keys and which side dialled.
- Every frame after the two proofs is encrypted and authenticated with keys derived from that exchange,
  on the link and on each farm connection between the two peer services.
  So a process that relays the proof can neither read nor change what follows.
- A key learned from a tailnet answer counts as recorded once a connection has proved it.
  A key from an SSH join (D5) counts as recorded at once.
  Until a learned key is recorded, the next answer from that node replaces it.
  What D1's flags bound to the replaced key then drops, and `lym peer list` says so.
- A new name is taken only over a connection that proves the recorded key, and never one that another entry holds.
  The entry takes the new name, what D1's flags bound to its key follows,
  and the key line of a machine linked over SSH (D5) is rewritten under the new name.
- A new key under a known name is never taken by itself, from the same node id or another.
  `lym peer list` names it, with `lym peer forget <machine>` (D8) as the way forward.
- A second name with a second key from one node id is a second peer.
  Two WSL distributions behind one Windows host are such a pair.
- A peer with no recorded node id gets one at its first proven tailnet connection.
- A machine holds at most 64 peers, and `lym peer list` names any it turned away.

Rationale: Tailscale authenticates the node behind an address, so the address is what may vouch for a new machine's key.
It does not tell apart the processes on that node, so only the recorded key vouches for a known peer.
Bound: two groups can join as a new machine, and Open risks says what that grants:
whoever can add an untagged node to the operator's own tailnet user,
and any process that can send from a node already listed there.
Neither can take a known peer's entry.
A process of the second group can relay or cut a known peer's connection, and gains nothing by relaying it.

### D4 — A WSL distribution reads its Windows host's tailnet status

The Windows script registers a scheduled task of its own for the status feed, apart from the logon steps.
Once a minute that task hands the distribution the host's `tailscale status --json`,
through `wsl.exe` as the operator's user.
The script also starts the task, so the feed runs before the operator's join and after every logon.
Each run of the task hands the status over once and ends,
since what Task Scheduler does with a second start of a running task is unverified.
`lym farm logon` keeps its single run, since `schtasks /run` on it is the documented way to point the ports anew.
The distribution then dials its peers as any machine does.

A connection that arrives through the Windows port proxy hides its source.
One that proves a key the distribution already holds is served.
Any other is told this machine's own name, its key for the name the caller gives,
and the public release key this machine trusts.
It is told nothing more, except that a machine that proves a blocked key is told of the block alone (D8).
The distribution keeps the key it made for that name, under the cap `peerengine.DiscoveryKey` has today,
and records nothing else about such a caller.
Past the cap the oldest key that no connection has proved goes, and its caller learns a new one at its next dial (D3).
The key for a machine that is or was a recorded peer never goes that way.
The caller learns from the address it dialled, and the distribution learns by dialling back.

- With a feed older than three minutes the distribution learns no new peer, and keeps the peers it knows.
- A distribution with `tailscale` installed in it reads its own status and needs no feed.
- On a new WSL machine the join first writes the Windows script and stops, recording no role.
  The operator runs the script, which brings the feed, and then the join.
- For a join with `--send` alone the script holds the status feed and the step that points the discovery port at WSL,
  at once and at every logon, and none of the farm's steps.
  A later join with `--farm-for` prints the full script as a lacking root step.
- An own-user WSL machine gets no Windows script.
  Without its own `tailscale` it joins with `--ssh`, and the join says so.

Rationale: today a WSL distribution takes anyone who reaches the port as the operator's machine.
With a feed or its own `tailscale` on each, two WSL distributions now find each other too.
A WSL farm that has the script already runs it once more, since the script changes.
Bound: any caller that reaches the port learns a name, a key and a release key, which are all public.
The caller pins that release key only by the operator's yes (D11).

### D5 — `--ssh` links two machines in one step, in either direction

`lym peer join --ssh <destination>` uses the operator's own login to a machine that has already joined.
`lym peer join <machine>` does the same with the address the local network gave (D17).

1. It logs in as the operator's user there, never the farm user.
   It uses whatever the operator's `ssh` uses, a password included.
   `ssh` shows a new host key for the operator to confirm.
2. Through that login the two machines trade names, keys, roles and release keys.
3. The machine logged in to writes one line into that user's `authorized_keys`:
   this machine's key for it, restricted to the forced command `lym peer link <machine>`.
4. This machine records the destination and the confirmed host key, and later sessions accept that host key alone.

On the far machine, steps 2 and 3 are one command, `lym peer admit <machine>`.
It refuses under a lym strand and outside an SSH login, and the shell guard's peer grant row names it.

Whichever machine can log in runs the command.
When only the machine already in the group can, the new one joins first.
The other then runs the join that names it, which adds the link and keeps its own role.
That case takes one command on each machine.
A destination that has not joined is refused, naming `lym peer join` there.
A changed key or host key is refused until the operator runs the join again.

Rationale: a login as the operator on the far machine is stronger proof than a compared code.
Bound: the key line runs one lym command, and its `restrict` option gives no shell, terminal or forwarding, sshd(8).
The link reaches the named machine alone, and a third one only through a relay the operator turned on (D18).
The far side cannot tell an agent that holds the operator's SSH login from the operator;
such an agent already has the operator's whole account there.
That holds for an agent on the far machine too, when it can log in there over SSH as the operator.
`lym peer admit` knows an SSH login by the environment sshd sets, which a process of that account can also set itself.

### D6 — One kind of connection carries everything, opened by the side that can

Two linked machines talk only through their peer services.
Each connection opens with the key proof.
It then says what it is: the link itself, or a farm connection for one hub.

- On a tailnet either side dials the other's discovery port, and the sender opens the farm connections.
- Over SSH the side that holds the login opens every session, for both directions of gate runs.
  Each session's forced command relays it to the far peer service.
- A peer service hands a farm connection to its hub's listener or to its farm server over a local unix socket.
  The farm server takes one only from the user its machine's peer service runs as.
- The hub's farm token travels over the link, and the listener opens no TCP port.

The link names the hubs whose `gate.farm.enabled` is true, each with its origin and OS packages.
It never names any other hub.
At most one link per peer is open.
At most one link per peer is open.
Where several kinds are possible the tailnet one is used, then SSH, then a relay (D18).
A peer service that dies cuts the runs it relays.
Such a run ends with no verdict and goes the way a failed farm attempt goes today.

Rationale: today's `farmwire` authenticates and does not encrypt, so every byte now travels inside Tailscale or SSH.
A proven connection between two peer services also encrypts by itself (D3),
since a tailnet address does not tell apart the processes on its node.
Direction stops mattering, since neither end's role depends on who dialled.
This replaces the direct dial to the listener, the reverse forward with its pinned ports
and the own-user relay session per hub.
The new farm server dials no address of a pairing an earlier build stored, and removes those pairings.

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

### D8 — Keeping one machine out, and forgetting one

`lym peer block <machine>` ends the link, drops the machine's entry and keeps it out by name, key and node id.
`lym peer block <machine> --remove` lifts that, and the machine is then learned anew.
`lym peer forget <machine>` drops the entry with no block, for a machine that was reinstalled.
`--remove` and `forget` let a machine in again, so both refuse under a lym strand and stand in the shell guard's row.
`block` and `forget` also remove the machine's key line (D5).
A machine linked over SSH comes back only by a new join that names it.
`block`, `forget` and `lym peer leave` keep this machine's own key for the other one,
so a machine that comes back proves the key the other side still records.

A machine that proves a blocked key is told that it is blocked, and nothing else, behind a port proxy too.
One linked over SSH is told over the open link before the block ends it.
With no link open its login fails, and `lym peer list` there names a block or a forget as the likely cause.

A run granted before a block finishes over its open farm connection; no new lease is given.
Forgetting or blocking a machine drops what `--farm-for` and `--trust-orch` bound to it.
When it is the last machine `--farm-for` names, the farm half drops, as with `--farm-for none`.
Both verbs say what they drop, and name `lym peer join --farm-for <machine>` as the step that serves the machine again.

Rationale: once links form by themselves, removing one without a mark would bring it back within a minute.
Bound: a block covers this machine alone.
By its node id it also keeps out any other machine behind the same node, such as a second WSL distribution.
A machine added to the tailnet anew has a new node id, and with a new key and name it is a new machine to every member.
To shut one out everywhere, the operator removes it from the tailnet and closes the way it got in.

### D9 — One slot pool per machine

A farm offers one pool of run slots to all its senders.
The pool is `--slots`, or the slot capacity `lym peer approve` proposes today.
`lym peer slots <count>` changes it, with the yes and `--yes` it has now.
Caps per peer go away, and grants keep today's order: the sender's priority, then arrival.
The RAM root is sized from the pool where it is sized from the sum of the caps today.

Rationale: a pool that sums a cap per peer would grow with every machine that joins by itself.
Bound: one busy sender can fill the pool until its runs end.

### D10 — A link does not make another machine's orch trusted

Every link carries orch mail.
It is stamped `trusted orch` only for a machine the operator named with `--trust-orch`, and `untrusted` for any other.
Mail the Slack relay carries is stamped as today: trusted when its sender is an orch.
The relay's `lym approve` still decides whose mail it delivers.
Creel keeps the first copy of a message, so once a machine approved over Slack also links,
its mail comes over the link and is stamped `untrusted` until the operator names it with `--trust-orch`.
The relay's approval is not bound to the link's key, so it does not carry over.
The join lists the machines approved over Slack that it finds, so the operator can name them.

Rationale: approval grants this trust today.
Exchanging gate runs must not let a machine that joined by itself instruct this machine's agents.

### D11 — The release key is pinned only while the operator watches

A machine that trusts no release key pins one only inside `lym peer join`.
Before the yes, the join waits a bounded time for a first round.
It asks peers for their name, node, release key and their key for the asker.
The round says that the asker has not joined, so no peer records it, though each keeps the key it made for it (D4).
The names in D1's flags bind to those keys.
The join shows the machines found and the release key they name, and the same yes pins it.
A round that finds two different keys pins none and names `lym machine release trust`.
A join over SSH pins the key on the far machine too when that one trusts none, and shows that it does.
On a farm-user machine a new pin makes the peer setup script a lacking root step, since the login holds the key.
A machine left without a key exchanges runs with peers of its own build.
It takes no release until a later join pins one.

Rationale: a release runs unconfined as the operator, so the background never decides whose key counts.

### D12 — The hub keeps one switch

`gate.farm.enabled` alone decides whether a hub's code may leave the machine.
When it is true, the code may go to every farm that takes this machine's runs.
`gate.farm.peers`, `gate.farm.ssh`, `gate.farm.transport` and `gate.farm.listen` leave the template.
No loader reads them any more.
No drop entry removes them: a hub's file keeps them for a machine still on an older build,
and the load warns of each, with an unset that names the layer holding the key as the way forward.
For the machine file that is `lym config gate --layer machine --unset <key>`,
as the warning for the retired `gate.farm.slots` says today.
Equal candidates are ordered by machine name.
`gate.farm.tier_parallel`, `beam.gate_host` and `lym peer keep-off` keep their meaning.
`lym gate farm throttle` names a farm by its machine name.

A hub with `gate.farm.enabled` true gets a config reinterpretation that leaves the value and mails the prime orch once:
the hub's code may now go to every farm that serves this machine, and `gate.farm.enabled` set to false stops it.

Rationale: this is the operator's wanted meaning, and the mail makes the widening visible.
Bound: no code leaves a machine that did not join with `--send`, whatever the hub says.

### D13 — Swap no longer shuts a machine out

The own-user server's systemd unit sets `MemorySwapMax=0`.
The server, its runs and the files they write in the RAM root then stay out of swap.
The rest of the machine keeps its swap.

- The server's own swap probe passes when `/proc/swaps` lists nothing, as today,
  or when its cgroup or one above it holds `memory.swap.max` 0.
- The probe that runs before the unit starts, in the caller's cgroup, leaves swap to the server inside the unit.
  While swap is on it checks that the user manager holds the memory controller, and refuses when it does not,
  since the start would not show the refusal of the server inside the unit.
- An own-user server started without a unit is refused while swap is on.
- The way forward of both refusals is a systemd user manager that holds the memory controller, or turning swap off.
- A farm-user server has no such unit, so its way forward stays turning swap off.

Rationale: this keeps a run's files off the disk, as the probe does, with no root step on an ordinary laptop.
Bound: the farm's memory cannot be paged out, so a full RAM root presses on the machine's other programs.
`lym peer ram-root` lowers its size to 16384 MB and no further.
A laptop with little more memory than that is a poor farm.
A laptop that hibernates writes the RAM root to disk with the rest of its memory.
This record assumes that the cgroup's limit does not stop that; it was not tried.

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

### D17 — Opted-in machines find each other on the local network

A joined machine's peer service announces itself by multicast on each network interface with a private address, the tailnet's left out.
The announcement holds a protocol label, the machine's lym name, its SSH port and a fingerprint of its host key.
It names no user, hub, role or repository.
A machine that has not joined neither announces nor listens.

- `lym peer list` shows a machine heard within the last minutes under its name, as found and not linked.
- `lym peer join <machine>` links with it by D5's steps, at the address the announcement came from.
  `lym peer join <user>@<machine>` names the login where it differs from this machine's user.
  The host key is shown for the operator to confirm, and one that differs from the announced fingerprint is refused.
- After that one join the two connect by themselves whenever they share a network.
  The announcement gives the address of the moment, and the recorded host key and peer key prove the machine.
- Two found machines that claim one name are both listed with their addresses, and a join by that name is refused,
  naming `--ssh`.
- `--ssh <destination>` stays for a network that stops multicast, and for a WSL distribution that its Windows host hides.
  `lym peer list` says when this machine cannot announce or listen.

Rationale: the operator wants machines to find each other and to choose one by name (2026-12-23).
A local network vouches for no one, unlike a tailnet, so finding a machine there links nothing before that one choice.
Bound: anyone on the network sees that a machine with that name runs lym.
A forged announcement gets at most a line in the list and an SSH dial, which the unconfirmed host key stops.

### D18 — A machine linked with both ends may relay between them

A machine joined with `--relay` connects two of its peers that have no link of their own.
It introduces each of them to the other: name, public key and role, over the links it has proved.
The two then open their connection through it.

- The key proof and the encryption of D3 run between the two ends.
  The relay passes the bytes on and can neither read nor change them.
- The relayed connection carries what a direct one does: gate runs, releases and mail.
  Each end enforces its own role (D2), so the relay's own role lets nothing through and holds nothing back.
- The relay runs nothing for either end and lends no run slot.
- An introduced key counts as recorded once a connection has proved it.
  The rules of D3 for a known name and a new key hold, and an introduction never replaces a key or a name already recorded.
- A machine introduces only peers it is linked with directly, so a route never passes two relays.
- An introduced peer is recorded with the relay that introduced it, and `lym peer list` shows it as `via <relay>`.
  Another relay may carry it later, since the key proves it.
  An end that blocks or forgets the relay drops the peers it knows through that relay alone.
- A block of the introduced machine itself (D8) holds whichever relay introduces it.
- When the relay goes away the relayed runs end with no verdict, and go the way a failed farm attempt goes today.
  `lym peer list` and the refusal name the relay that is away.
  A direct link that comes up takes the next run, and an active one finishes where it is.

Rationale: a machine that cannot join the tailnet reaches a farm there through one that shares its local network
(the operator, 2026-12-23).
The relay is off until the operator turns it on, since it opens a way between two networks.
Bound: both ends take the relay's word for who the other one is.
A machine served through it gains no more than the relay itself could get by sending runs in its own name,
except on a farm whose `--farm-for` names machines, where the introduced one must be named too.

### D16 — The glossary follows

These lines change in `internal/heddleengine/glossary.md`, and in the core file where a term has a line there:

- **peer**: a machine linked with this one after both were opted in,
  which exchanges gate tier runs with it as their roles allow.
  Never: node, cluster member, mesh member.
- **opt-in**: the operator's `lym peer join` on a machine, which lets it be found and link with peers.
  Never: approval, pairing.
- **role**: what an opted-in machine does for its peers: sends, farms, relays, any of them or none, and for whom it farms.
  Never: mode.
- **relay**: an opted-in machine that carries encrypted traffic between two of its peers that cannot reach each other.
  Distinct from the run relay. Never: proxy, gateway.
- **peer service**: the operator's process on an opted-in machine that finds peers, holds the links
  and carries gate runs, releases and mail over them. Never: daemon, agent.
- **pairing code**: removed.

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

- **The new machine's own opt-in is enough, by the operator's decision (2026-12-23).**
  Someone who gets into the operator's Tailscale account,
  or any process that can send from a node already listed there, can therefore add a machine that does the following:
  - runs code on every machine with `--farm-for all`, inside the farm's sandbox;
  - as a farm, receives the code of every hub with `gate.farm.enabled` true, and answers with false passes;
  - as a farm, sends back files a run wrote, which land in the sender's worktree;
  - as a sender, names distribution packages that a farm-user machine's root script installs at its next run.

  It cannot have a release installed (D11), instruct an agent (D10) or log in anywhere.
- Whether multicast passes on the operator's own networks was not tried; `--ssh` is the way when it does not.

## Acceptance criteria

Behavior, held by extending the tests named or their successors:

- D1, D2, D8, D14: the verb table test in `internal/peercli` covers a first join with no role, which links and allows no run,
  and a join with no terminal and one under a strand, both refused.
  D5's `lym peer admit` under a strand is refused too, as a row.
  It covers a role change, a name in `--trust-orch` that is neither linked nor found, refused,
  and a leave after which `lym machine start` starts nothing.
- D2: the lease and placement tables in `lymnet/farmcore` cover each half of the role missing,
  with the refusal naming the machine to change.
- D3, D4: the two-service meeting test in `lymnet/peerservice` covers two machines that link with no approval.
  A machine of another user, a tagged one and one that has not joined do not link.
  A known name with an unproven new key is refused, from the same node and from another.
  A renamed machine that proves its key keeps its entry.
  Two machines behind a proxy that hides the source learn each other by dialling, and record no caller as a peer.
  A relay that passes the frames of two known peers on and changes one frame after the proof has its connection ended.
  A proof made for one connection is refused on another.
- D5, D6: one new flow test at `tier1` runs two peer services over a real local sshd.
  Only one side can log in, and a farm connection passes in each direction.
  A hub with `gate.farm.enabled` false is not named to the peer.
  No existing test links two peer services over SSH.
- D17: the same flow finds the other service by its announcement, lists it as not linked, and links only after the join by name.
  A changed address reconnects with no new join, and a wrong host key is refused.
  A machine that has not joined announces nothing.
- D18: a second flow at `tier1` runs three peer services, where the first and the third reach only the middle one.
  With `--relay` a gate run passes from the first to the third, and without it neither learns of the other.
  A relay that changes one byte has the connection ended, and stopping the relay ends the run with no verdict.
  An introduction under a known name with another key is refused, and so is one of a blocked machine.
- D7: the release flow in `internal/farmlive` covers a farm that updates its own server and one whose stopped server is updated and started.
  A release whose server fails to start is recorded as failed, named in `lym peer list` and not tried again until `lym peer start`.
- D8: the meeting test covers a blocked machine that comes back under a new name on the same node and stays out.
- D9: the pool test in `lymnet/peerengine` covers one pool shared by several senders, and the RAM root sized from it.
- D10: the inbound mail test in `internal/creelengine` covers a linked machine that is not named.
  Its mail is stamped untrusted.
- D11: the verb table covers a join that pins the shown key, one that finds two keys and pins none,
  and one answered with no, after which no peer has recorded the machine.
- D12: the config tests cover the four retired keys kept in the file, warned of and unread, and the one mail per hub.
- D13: the probe table in `lymnet/farmserve` covers swap on with the limit, passing, and swap on without it, refused.
  The own-user start test covers a start through the unit on a machine with swap on.
- D15: a record written by today's build reads as not joined, and the refusal names `lym peer join`.
  A join then drops the old approvals and their key lines.

Review checks:

- Review: D14 `docs/gate-farm.md` describes the opt-in for a tailnet machine, an SSH machine and a WSL farm,
  and names no removed verb or key.
- Review: D14 no refusal, note or way forward in the code names a removed verb.
  That includes creel's and the deploy tool's.
- Review: D16 the glossary lines read as D16 gives them, and no message or doc calls a machine approved.
- Review: D13 `docs/gate-farm.md` says what swap means for a farm, with and without the systemd unit,
  and that a laptop that hibernates writes the RAM root to disk with the rest of its memory.
- Review: D15 `docs/gate-farm.md` gives the move of a machine paired today as the three steps of D15.
- Review: D17, D18 `docs/gate-farm.md` says what an announcement shows on a network and what a relay can and cannot see.
- Review: D2 no code, message or default names one of the operator's own machines.

Live trial, run by the operator after landing, its result a study under `docs/research/`.
The machine names below are the operator's own setup and stand only here:

- D15: Neve and Septim each get the new `lym` and join, and a gate call from Neve then runs on Septim.
- D3, D4: a third machine on the tailnet joins, and both list it within two minutes with no step on them.
- D17: OSL46 joins on the same LAN as Neve, each lists the other by name, and one `lym peer join <machine>` links them.
  If multicast does not pass there, `--ssh` does it.
- D18: Neve relays, and a gate call from OSL46 runs on Septim through it.
  With Neve off the LAN, the next call names the relay that is away.
- D7: a later release reaches every machine over the links, OSL46's through the relay.
  A second trial link is made the other way round, from the machine already in the group.
- D2: one tier 1 gate call passes in each direction the roles allow.
  One in a direction they do not allow is refused, naming the role.
- D13: a laptop serves a run while `/proc/swaps` lists its swap file and the server's cgroup holds `memory.swap.max` 0.
  The server's `memory.swap.current` reads 0 afterwards.
- D8: a blocked machine's next call is refused and names the block.

## PATTERN changes

- `PATTERN-peer-join` — changes: Joining a peer: only the operator's `lym peer join` at a terminal; keys only from their untagged tailnet nodes, SSH or a linked relay, proven on every connection; a LAN announcement links nothing; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test)
- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, carried by the two peer services inside Tailscale or SSH; each machine enforces its own role; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for the orch of a trusted hub or of a machine the operator named as trusted, never by a peer link alone. (test)

## Notes for the plan writer

- A workable order is: the record with its role; key proof and learning; the carried farm connection;
  the farm's own start and release; the SSH join; the local network; the relay; config keys and removed verbs; docs.
- D13 stands alone and can land first.
- `farm-faults-are-infra-faults` lands first and edits refusals that name verbs D14 removes.
  Each task split from this design that changes a path that task changes carries it in `depends_on`,
  directly or through another task of the split, for as long as it has not landed.
- `machine-start-fa-followup-a9db22` stays queued.
  If it has not started when the split tasks are filed, the hub's orch proposes to the operator that it be dropped,
  since D2, D7 and D14 replace what it asks for.
- The background files of the three PATTERN entries, and of `PATTERN-lym-release` and `PATTERN-network-module`,
  name tests and routes this work replaces.
