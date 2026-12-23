# One opt-in per machine for peer gate runs

## Goal

An operator opts a machine in once, with one command that states its role.
Opted-in machines then exchange gate runs in every direction their roles allow, over Tailscale or over SSH on the LAN.
No machine needs an approval per pair, a carried token or a machine name in a hub's config.

In this record a **sender** is a machine whose hubs send tier runs, and a **farm** is a machine that runs them.
One machine may be both.

## Scope

In:

- The opt-in verb, the machine's role, and the verbs it replaces.
- Finding and learning peers on a tailnet, WSL distributions included.
- Linking two machines over SSH, whichever of them can log in to the other.
- One way to carry gate runs, releases and mail between two machines over either kind of link.
- The hub's switch, and the config keys it makes needless.
- Swap on an ordinary machine that serves as a farm.
- The move of machines and hubs paired today.
- A live trial on real machines, described here and run later by the operator.

Out:

- How a run is confined on the farm, what a run sends, and how placement weighs machines.
- Farm faults and build skew handling, which the board entry `farm-faults-are-infra-faults` owns.
- Relaying between two machines through a third.

## Decisions

### D1 — One verb opts a machine in and states its role

`lym peer join` opts this machine in. Its flags are:

- `--send`: this machine's hubs may send tier runs to farms.
- `--farm-for all` or `--farm-for <machine>,…`: this machine runs tier runs for every linked sender,
  or for the named ones alone.
- `--ssh <destination>`: also link with the machine at that destination, see D5.
- `--slots <count>`: the run slots this machine offers, see D9.
- `--trust-orch <machine>,…`: see D10.
- `--own-user`: serve as the operator's own user, on a machine whose mode is another or not recorded.

The first join needs `--send`, `--farm-for` or both, and refuses without them.
A later join changes only what its flags name; `--send=false` and `--farm-for none` drop a half of the role.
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
This gives the operator's three machines their roles:

| Machine | Joins with |
| --- | --- |
| Septim | `--farm-for all` |
| Neve | `--send` |
| OSL46 | `--send --farm-for all --ssh <Septim>` |

Neve serves no one, so it is never a farm for OSL46.

### D3 — A tailnet peer is learned from the tailnet's own word

An opted-in machine finds the opted-in, online, untagged machines of its own tailnet user.
It links with each without asking.
It learns a peer's name and key only over a connection whose far address its own tailnet status lists for such a node.
It records the peer with that node's stable id, the `ID` field of `tailscale status --json`.

- Every later connection proves the recorded key, except one that carries signed releases alone (D15).
  The two sides exchange fresh ephemeral X25519 shares.
  Each side signs these with its key for that peer, under a fixed label of this protocol:
  both shares, both machine names as this connection states them, both public keys and which side dialled.
- Every frame after the two proofs is encrypted and authenticated with keys derived from that exchange,
  on the link and on each farm connection between the two peer services.
  So a process that relays the proof can neither read nor change what follows.
- A key learned from a tailnet answer counts as recorded once a connection has proved it.
  A key from today's approval (D15) or from an SSH join (D5) counts as recorded at once.
  Until a learned key is recorded, the next answer from that node replaces it.
  What D1's flags bound to the replaced key then drops, and `lym peer list` says so.
- A new name is taken only over a connection that proves the recorded key, and never one that another entry holds.
  The entry takes the new name, what D1's flags bound to its key follows,
  and the key line of a machine linked over SSH (D5) is rewritten under the new name.
- A new key under a known name is never taken by itself, from the same node id or another.
  `lym peer list` names it, with `lym peer forget <machine>` (D8) as the way forward.
  On a machine whose role is still derived (D15) it names `lym peer join` after that.
  Such a machine learns no new peer before the join.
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
One that strips the proof from what it relays leaves a link that carries signed releases alone (D15).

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
When only the machine already in the group can, the new one joins first with its role.
The other then runs `lym peer join --ssh <new machine>`, which adds the link and keeps its own role.
That case takes one command on each machine.
A destination that has not joined is refused, naming `lym peer join` there.
A changed key or host key is refused until the operator runs the join again.

Rationale: a login as the operator on the far machine is stronger proof than a compared code.
Bound: the key line runs one lym command, and its `restrict` option gives no shell, terminal or forwarding, sshd(8).
The link reaches the named machine alone, and no third one through it.
The far side cannot tell an agent that holds the operator's SSH login from the operator;
such an agent already has the operator's whole account there.
That holds for an agent on the far machine too, when it can log in there over SSH as the operator.
`lym peer admit` knows an SSH login by the environment sshd sets, which a process of that account can also set itself.

### D6 — One kind of connection carries everything, opened by the side that can

Two linked machines talk only through their peer services.
Each connection opens with the key proof, except D15's release-only link.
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
Where both kinds are possible the tailnet one is used, and SSH stands in while it is down.
A peer service that dies cuts the runs it relays.
Such a run ends with no verdict and goes the way a failed farm attempt goes today.

Rationale: today's `farmwire` authenticates and does not encrypt, so every byte now travels inside Tailscale or SSH.
A proven connection between two peer services also encrypts by itself (D3),
since a tailnet address does not tell apart the processes on its node.
Direction stops mattering, since neither end's role depends on who dialled.
This replaces the direct dial to the listener, the reverse forward with its pinned ports
and the own-user relay session per hub.
The new farm server dials no address of a pairing an earlier build stored.
It removes those pairings once it serves.
A server that fails its start probes thus leaves them to the build it falls back to.

### D7 — A farm starts and updates its own farm server

The farm's own peer service starts its farm server when the role has `--farm-for`, and keeps it running.
It stops the server when the role drops that half.
In own-user mode it uses the systemd user unit.
In farm-user mode it logs in to the farm user over the machine's own loopback sshd, with a key made for that alone.
Once the farm user's server runs the new build, no other machine's key reaches the farm user,
and the key's line admits loopback addresses only.

The policy carries that key as a peer entry under the machine's own name with no hub.
Today's `lym farm keys` renders such an entry as a restricted login with no port.
A farm user's `lym` of today's build therefore admits it.
The entry is told from a sender's by its name, and no lease is given under that name.

The policy also lists the senders this machine farms for, each with the hubs its link names.
The lease check reads the role and those hubs.
Today's `lym farm keys` refuses the whole policy when one entry has no key, and it renders no source limit.
So until the farm user's server runs the new build, the policy keeps the peers approved today with their keys,
and a sender learned meanwhile waits outside it.
Those peers keep their logins to the farm user that long, which cuts no run that is active at the upgrade.

A release arrives over the link and the peer service installs it.
The farm user's server takes it from the release share, as today.
When no farm server runs, or one that holds no run has neither taken nor refused the release within a bound,
the peer service puts it in through the login's `release-install`, which runs no `lym` there, and starts the server.
A server that waits for its active runs is never stopped for a release.
Nor is one that refused the release: it serves on, and `lym peer list` names the refusal.
A server of today's build cannot tell the peer service of a refusal,
so while its process runs, the peer service leaves it to take the release from the share.
When the server put in through the login fails, the peer service puts the release that served before back the same way:

- An install by the new build first keeps the release it replaces beside the release directory,
  with its manifest, signature, plugin tar and `lym`.
  The swap back sends that copy.
  A release is kept only when the installed `lym` hashes to that release's manifest
  and the farm user's server has reported running that release.
  The peer service records the serial the server reports, so whatever installs next can read it.
  Otherwise the earlier copy stays, as it does when the replaced release was refused.
- On the machine that signs releases no install runs, so the deploy takes the copy by the same rule.
  It does so before it puts the new `lym` in place, since that comes before the release gate and the signing.
- Before the swap back, the peer service records the failed release's serial as refused for the farm user
  and withdraws it from the release share.
  Until a newer release arrives it shares none, and it puts in none but the kept copy.
  `lym peer list` names the failed release and its cause, with two ways forward:
  deploy a newer release, or mend a cause that lies on the machine and run `lym peer start`, which lifts the refusal.
- At the first upgrade today's build does the install and keeps no copy.
  A server of today's build that runs then falls back by itself, since it keeps its own previous binary.
  A farm whose server was stopped has nothing to go back to when the new one fails.
  Nothing is recorded as refused there, and the peer service goes on trying to start the server.
  `lym peer list` names the failed release and the server's log, which takes root to read,
  with two ways forward: mend the cause on that machine, or deploy a newer release.
  The same holds at any later upgrade of a farm that has no kept copy yet.

Senders no longer deploy to a farm.
A farm server takes its release key from its own machine and never from a caller.

A peer service restarts when the installed `lym` is another build than the one it runs, whatever put it there.
It first takes no new run and waits until no run it relays is active.
It then closes its farm connections and restarts.
It records the build it runs, which D15 uses.

Rationale: a sender that cannot log in to a farm could never start it.
Removing foreign logins to the farm user also removes the largest reach a peer has today.

### D8 — Keeping one machine out, and forgetting one

`lym peer block <machine>` ends the link, drops the machine's entry and keeps it out by name, key and node id.
`lym peer block <machine> --remove` lifts that, and the machine is then learned anew.
`lym peer forget <machine>` drops the entry with no block, for a machine that was reinstalled.
`--remove` and `forget` let a machine in again, so both refuse under a lym strand and stand in the shell guard's row.
`block` and `forget` also remove the machine's key line (D5).
A machine linked over SSH comes back only by a new `lym peer join --ssh`.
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
| `lym peer join <machine>`, the groundwork verb | gone; `lym peer list` names what each link lacks |
| `lym peer revoke` | `lym peer block` |
| `lym peer serve on`, `lym peer serve off` | the role in `lym peer join` |
| `lym gate farm pair`, `lym gate farm start` with `--repin` | gone; the peer services do both |
| `lym peer start` | repairs units and root scripts, and lifts D7's refusal of a release; grants nothing, and starts nothing before a join |

`lym peer list` shows this machine's role.
Per peer it shows the peer's role, the kind of link and the runs possible each way,
with the cause and way forward of each that is not.

### D15 — Machines paired on a tailnet today keep working

A peer record with approved peers and no role reads as joined, with this reach:

- It farms for the peers whose hubs it accepted, for those hubs alone, and for none with serving off.
- It sends when it has an approved peer and a live hub with `gate.farm.enabled` true.
  It then sends to any approved peer that accepts it, also one a hub's `gate.farm.peers` left out; D12's mail says so.
- Its pool is the sum of its caps, and the peers it approved keep their trusted orch mail.
- It learns no new peer by itself until the operator runs `lym peer join`, which needs no role flags there.
  An SSH link another machine makes to it is taken, since that takes the operator's login.

The new build writes this role into the record once, at its first read of a record with approved peers and no role.
It marks the role as derived, and the operator's first `lym peer join` removes the mark.
From then on the role changes only by `lym peer join` and `lym peer leave`, and by D8's rule for the last named machine.
When no hub had `gate.farm.enabled` true at that read, the role has no send half.
A hub that sets it later sends nothing until the operator runs `lym peer join --send`,
and the gate call's refusal names that step.
Forgetting the only peer therefore leaves the machine joined.

That first `lym peer join`, run with no role flags, gives this result:

- `--farm-for` becomes the named list of the peers served today, now for every hub each peer's link names.
- The pool keeps its count, `--send` stays as derived, and the trusted machines stay trusted.

The join shows this role, the limit per hub that it ends and the pool before the yes.

A link to a machine whose build knows no key proof carries releases alone.
The shares and signatures of the proof (D3) therefore travel as added fields in today's frames,
which an older build ignores, and encryption starts only once both sides have proved their keys.
So the signed release reaches the other machine, and gate runs start again once the peer service on both runs it.
While the builds differ, the skew rule of `farm-faults-are-infra-faults` holds.

Today's peer service restarts only after its own discovery installed a release.
One whose machine got the new build from a deploy or by hand would keep running today's build.
The first deploy of the new build, `lym peer join` and the far side's `lym peer admit` (D5)
therefore each restart a peer service that has recorded no build (D7).
The deploy tool runs from the deployed checkout, so its new code does this at the first upgrade.
It checks for such a service after every production deploy that installed `lym`:
also on a machine with no release key, after a failed release gate and when HEAD moved.

A hub's farm listener and an own-user farm server install releases too.
Today's peer service counts a release so installed as current, and would never restart for it.
So the start of a farm listener and the start of an own-user farm server, each by the new build,
also restart a peer service that has recorded no build.
`lym` does this where it starts the listener, and not the package `lymnet/farmlisten`,
which may not import the unit code of the farm layer.
The own-user server's first process does it before it enters its namespaces.
A machine that starts neither after such an install keeps today's peer service
until one of the other steps here or a boot; `lym peer join` is the step the operator can always take.

The `lym` that does the restart is the installed production one, and the deploy restarts for the `lym` it installed.
The service's unit runs the installed `lym`, so a dev build would only bring today's build back.
None of them restarts a service that runs outside its systemd unit.
Each then names the way forward: end that `lym farm peer-service` process and run `lym machine start`.
A start with no terminal names it in its log, and `lym peer list` names it too.

A pair joined today over SSH alone has no such link.
The operator installs the new `lym` on both machines and runs `lym peer join --ssh` once.
Until then `lym peer list` and a gate call's refusal name that step.
Such a `lym` matches no release, so no release share brings it to a farm user's server.
On a farm with a farm user the operator therefore also runs the peer setup script,
which installs the operator's `lym` for the farm user.
The join and `lym peer list` name the script as lacking
while the farm user's `lym` is another build and no release brings the operator's.
An own-user server runs the operator's installed `lym`, so the peer service starts it anew once it holds no run.

Rationale: releases install by themselves, so an upgrade must not open a machine to one its operator never approved,
nor cut a tailnet farm off.

### D16 — The glossary follows

These lines change in `internal/heddleengine/glossary.md`, and in the core file where a term has a line there:

- **peer**: a machine linked with this one after both were opted in,
  which exchanges gate tier runs with it as their roles allow.
  Never: node, cluster member, mesh member.
- **opt-in**: the operator's one `lym peer join` on a machine, which states its role and lets it link with peers.
  Never: approval, pairing.
- **role**: what an opted-in machine does for its peers: sends, farms, or both, and for whom it farms. Never: mode.
- **peer service**: the operator's process on an opted-in machine that finds peers, holds the links
  and carries gate runs, releases and mail over them. Never: daemon, agent.
- **pairing code**: removed.

### Added after Discussion (arbiter, 2026-12-23): The tasks split from this design wait on farm-faults-are-infra-faults

Decision: This answers the second question of finding F18 in round 1. Each task split from this design that builds on D15's skew rule, or that edits a refusal farm-faults-are-infra-faults also edits, carries farm-faults-are-infra-faults in its depends_on, directly or through another task of the split. D13 stands alone and needs no such dependency. This task's own board entry gets none, since this run only designs and lands no code. The first question of F18, whether machine-start-fa-followup-a9db22 still runs, is not answered here, and the second Open-risks bullet stays until it is.

Rationale: The Scope leaves build skew handling to farm-faults-are-infra-faults, D15 rests on its skew rule while builds differ, and the Notes for the plan writer say that it lands first and that D13 can land first on its own. The board holds that order only through depends_on.

### Added after Discussion (parent, 2026-12-23): The queued peer fixes keep their place until this design is approved

Decision: The task machine-start-fa-followup-a9db22 stays queued and runs if its turn comes before this design's tasks are filed. If it has not started when they are filed, the hub's orch proposes to the operator that it be dropped, since D2, D7 and D14 replace what it asks for. Each task split from this design that changes the paths farm-faults-are-infra-faults changes depends on that task, as D15 and the Notes assume, for as long as it has not landed; the other parts do not wait on it. Remove the second Open risks bullet, on machine-start-fa-followup-a9db22, since this answers it.

Rationale: The operator has not read this design yet, so dropping a fix of today's code now would rest on an unapproved design. The cost of keeping it is one small change replaced later. Tasks wait on each other here only over shared paths.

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

- The opt-in on the new machine is enough, as the board entry tells this design to assume.

## Open risks

- **The operator's open choice: is the new machine's opt-in enough?**
  With it alone, someone who gets into the operator's Tailscale account,
  or any process that can send from a node already listed there, can add a machine that does the following:
  - runs code on every machine with `--farm-for all`, inside the farm's sandbox;
  - as a farm, receives the code of every hub with `gate.farm.enabled` true, and answers with false passes;
  - as a farm, sends back files a run wrote, which land in the sender's worktree;
  - as a sender, names distribution packages that a farm-user machine's root script installs at its next run.

  It cannot have a release installed (D11), instruct an agent (D10) or log in anywhere.
  A single yes from a machine already in the group would close all four:
  a new machine would wait in `lym peer list` until the operator confirms it once on any member.
  It would cost one command on a second machine per new machine.
  It would also need a signed admission that members pass on to each other, so that one yes counts everywhere.
  A link over SSH needs no such yes, since the operator's login on the far machine is one.
  Should the operator choose it, D3 gains that condition and the other decisions stand.

## Acceptance criteria

Behavior, held by extending the tests named or their successors:

- D1, D2, D8, D14: the verb table test in `internal/peercli` covers a first join with no role, a join with no terminal
  and a join under a strand, all refused.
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
- D7: the release flow in `internal/farmlive` covers a farm that updates its own server,
  one whose stopped server of today's build is updated and started, and one that swaps back.
  The swap back is of a farm that has taken two releases of the new build, and it does not take the failed one again.
  It covers a peer service that restarts only after a relayed run ended.
- D8: the meeting test covers a blocked machine that comes back under a new name on the same node and stays out.
- D9: the pool test in `lymnet/peerengine` covers one pool shared by several senders, and the RAM root sized from it.
- D10: the inbound mail test in `internal/creelengine` covers a linked machine that is not named.
  Its mail is stamped untrusted.
- D11: the verb table covers a join that pins the shown key, one that finds two keys and pins none,
  and one answered with no, after which no peer has recorded the machine.
- D12: the config tests cover the four retired keys kept in the file, warned of and unread, and the one mail per hub.
- D13: the probe table in `lymnet/farmserve` covers swap on with the limit, passing, and swap on without it, refused.
  The own-user start test covers a start through the unit on a machine with swap on.
- D15: a record written by today's build reads as the role D15 gives it.
  The cases are a sender, a farm and a machine with serving off.
  The meeting test covers a peer without key proof, whose link takes a release and no farm connection.

Review checks:

- Review: D14 `docs/gate-farm.md` describes the opt-in for a tailnet machine, an SSH machine and a WSL farm,
  and names no removed verb or key.
- Review: D14 no refusal, note or way forward in the code names a removed verb.
  That includes creel's and the deploy tool's.
- Review: D16 the glossary lines read as D16 gives them, and no message or doc calls a machine approved.
- Review: D13 `docs/gate-farm.md` says what swap means for a farm, with and without the systemd unit,
  and that a laptop that hibernates writes the RAM root to disk with the rest of its memory.
- Review: D15 the deploy tool, `lym peer join`, `lym peer admit`, the start of a farm listener
  and the start of an own-user farm server each restart a peer service of today's build, or name the way forward.

Live trial, run by the operator after landing, its result a study under `docs/research/`:

- D15: before any join, the first release of the new build reaches Septim and a gate call from Neve runs there.
- D1, D3, D4: Septim's Windows script has run again, and Neve and Septim each join with their role.
  A third machine on the tailnet then joins, and both list it within two minutes with no step on them.
- D5, D6: OSL46 joins over SSH on the LAN with one command, while Septim has no login to OSL46.
  A second trial link is made the other way round, from the machine already in the group.
- D2: one tier 1 gate call passes in each direction the roles allow.
  One in a direction they do not allow is refused, naming the role.
- D13: a laptop serves a run while `/proc/swaps` lists its swap file and the server's cgroup holds `memory.swap.max` 0.
  The server's `memory.swap.current` reads 0 afterwards.
- D8: a blocked machine's next call is refused and names the block.

## PATTERN changes

- `PATTERN-peer-join` — changes: Joining a peer: only the operator's `lym peer join` at a terminal, with a role; keys only from their untagged tailnet nodes, SSH or an old approval, proven on every connection but a release-only one; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test)
- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, carried by the two peer services inside Tailscale or SSH; each machine enforces its own role; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for the orch of a trusted hub or of a machine the operator named as trusted, never by a peer link alone. (test)

## Notes for the plan writer

- A workable order is: the record with its role and D15's reading; key proof and learning; the carried farm connection;
  the farm's own start and release; the SSH join; config keys and removed verbs; docs.
- D13 stands alone and can land first.
- `farm-faults-are-infra-faults` lands first and edits refusals that name verbs D14 removes.
- The background files of the three PATTERN entries, and of `PATTERN-lym-release` and `PATTERN-network-module`,
  name tests and routes this work replaces.
