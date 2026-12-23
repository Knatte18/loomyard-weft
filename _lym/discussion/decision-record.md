## Goal

One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH

Takes: Today's peer record, offers, approvals and peer link in lymnet/peerengine and lymnet/peerservice, and the refusals farm-faults-are-infra-faults leaves in internal/gatecli and lymnet/farmcore.
Today's carriers of gate runs stay as they are in this part: the farm server's dial to the hub listener, the login to the farm user and the own-user relay session per hub. The role alone decides which peers they serve, and the link keeps naming what they read, such as the listener's address, until peer-carried-farm-runs replaces them.
The four gate.farm keys keep their meaning until farm-hub-one-switch, so a hub still names its farms in gate.farm.peers.
Delivers: D1: join and leave with every flag but --relay, which D18 brings, and without the form that takes the name of a machine found on the local network, which D17 brings.
D2: both halves of the role, checked at placement and at every lease; the lease's check of the hubs the link names comes with D7.
D3: learning, the key proof and the encryption of the link; the encryption of each farm connection comes with D6.
D4: whole.
D5: whole for the link, with lym peer admit and the restricted key line; the farm connections over it come with D6.
D8, D9, D10 and D11: whole, but for what a blocked or forgotten relay drops, which D18 brings.
D14: lym peer offer, approve, revoke, serve and today's groundwork join go, and lym peer list shows role, link and the runs possible each way; the gate farm verbs go in farm-starts-own-server.
D15: a machine paired today reads as not joined, and its join drops the old approvals, keys and key lines; step 3, the farm user's script, comes in farm-starts-own-server.
D16: the lines peer, opt-in and peer service, and the removal of pairing code; the lines role and relay come in peer-lan-and-relay, since both name relaying.
While the farm user's login still takes peer keys, the policy lists only peers that --farm-for covers.
The entry PATTERN-gate-farm keeps its text in this part, and peer-carried-farm-runs rewrites it.
The pages of docs/gate-farm.md on pairing and peers describe the join.
Exports: The role, block and pool members of the peer record in lymnet/peerengine, called by internal/peercli, lymnet/peerservice, lymnet/farmserve, internal/gatecli and internal/machinecli.
The proven and encrypted connection in lymnet/farmwire, called by lymnet/peerservice.
The node ID of lymnet/tailnet, called by lymnet/peerservice.
The verbs join, leave, block, forget and admit, called by the operator, and link, called by the forced command.

## Scope

The part changes these packages:

- lymnet/peerengine (about 1000 changed lines)
- lymnet/peerservice (about 950 changed lines)
- lymnet/farmwire (about 250 changed lines)
- lymnet/tailnet (about 40 changed lines)
- lymnet/farmcore (about 130 changed lines)
- lymnet/farmserve (about 120 changed lines)
- lymnet/testkit/farmkit (about 60 changed lines)
- internal/peercli (about 1000 changed lines)
- internal/gatecli (about 180 changed lines)
- internal/gateslot (about 5 changed lines)
- internal/machinecli (about 80 changed lines)
- internal/creelcli (about 70 changed lines)
- internal/creelengine (about 70 changed lines)
- internal/shellguard (about 40 changed lines)
- internal/shuttleengine/claudeengine (about 15 changed lines)
- internal/stopclass (about 5 changed lines)
- internal/relayengine (about 5 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/farmlive (about 60 changed lines)
- internal/heddleengine (about 20 changed lines)
- cmd/lym (about 50 changed lines)
- docs (about 300 changed lines)
- pattern (about 60 changed lines)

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

### Added after Discussion (parent, 2026-12-23): The farm keeps its check of the hub until D7 replaces it (plan review round 1, F2)

Decision: Option (a) of F2. Card 5 (05-role-decides-runs) keeps AdmitOriginUnaccepted: Admit refuses in the order farm half, coverage, origin, row, and the origin refusal says that the sender has not named that hub yet and that gate.farm.peers on the sender must list this farm. The sentences that drop the check go, the paragraph on what the check lets through speaks of the hubs the sender named, and the overview no longer says that a farm takes any hub of a covered sender. From card 7 (07-peers-learned) on, RecordPeerWord writes those hubs, so the check asks the operator for no approval. AdmitPeerBlocked in card 6 (06-leave-block-and-forget) takes the next free value.

Rationale: This record keeps the text of PATTERN-gate-farm in this part, and that entry has both machines approve the hub at every lease. D2 leaves the new check of the hubs the link names to D7, which is no leave to run without a check until then.

### Added after Discussion (parent, 2026-12-23): Proved keys of unrecorded callers stay outside the cap, and the plan says so (plan review round 1, F8)

Decision: Option (a) of F8. D4 stands: only a key no connection has proved goes past the cap. Card 7 (07-peers-learned) replaces its sentence on the bound with: a caller that completes a proof leaves one key file per name it gives, past the cap, as D4 has it; off WSL only the operator's own untagged nodes can do so; behind the WSL port proxy any process that reaches the port can, and nothing bounds the number of files.

Rationale: D4 already settles which keys go. A cap on proved keys would let a flood of callers push out the key of a real machine, which then needs lym peer forget by hand. Such a caller gains no entry, no run and no mail; what it can do is leave small files, and the plan must state that plainly in place of a bound that does not hold.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - meeting-test-missing-blocked-node-new-name (class scope, severity MEDIUM, open in rounds 1)
  - refused-login-names-nonexistent-farm-flag (class design, severity MEDIUM, open in rounds 1)
  - ssh-close-kills-before-block-verdict-forwarded (class design, severity MEDIUM, open in rounds 1)
  - ssh-link-records-invalid-ip-destination (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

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
- D8: the meeting test covers a blocked machine that comes back under a new name on the same node and stays out.
- D9: the pool test in `lymnet/peerengine` covers one pool shared by several senders, and the RAM root sized from it.
- D10: the inbound mail test in `internal/creelengine` covers a linked machine that is not named.
  Its mail is stamped untrusted.
- D11: the verb table covers a join that pins the shown key, one that finds two keys and pins none,
  and one answered with no, after which no peer has recorded the machine.
- D15: a record written by today's build reads as not joined, and the refusal names `lym peer join`.
  A join then drops the old approvals and their key lines.
- Review: D16 the glossary lines read as D16 gives them, and no message or doc calls a machine approved.
- Review: D2 no code, message or default names one of the operator's own machines.
- D3, D4: a third machine on the tailnet joins, and both list it within two minutes with no step on them.
- D8: a blocked machine's next call is refused and names the block.

## PATTERN changes

- `PATTERN-peer-join` — changes: Joining a peer: only the operator's `lym peer join` at a terminal; keys only from their untagged tailnet nodes, SSH or a linked relay, proven on every connection; a LAN announcement links nothing; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for the orch of a trusted hub or of a machine the operator named as trusted, never by a peer link alone. (test)
