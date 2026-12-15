# Support log — lym-peer-mesh

## Interview

The session ran autonomously, so no operator answered; each question below was settled by an auto-pick recorded in the question ledger.

### Turn 1 — exploration

Three explore subagents read the farm, the machine and release records, and tenter and the language table.
Findings the design rests on:

- A hub pairs with one farm machine; the listener holds one connected farm and closes a second (`internal/farmlisten/` doc).
- Routing is local against farm only, by `beam.gate_host` and `gate.tiers.<t>.farm`; no per-language or per-peer routing exists.
- A farm serves many hubs from one slot pool, under the unprivileged `lymfarm` user, with namespaces, masks, seccomp and a RAM root; farm runs are never tented.
- The farm side has no display; status is read on the hub, through the listener's mirror.
- Machine approval across machines exists only for Slack mail, as a one-way pin in `slack-peers.json`.
- A linked machine in `lymrelease` is a signer or a pinned receiver; the farm and the hub's listener already carry releases both ways over `farmwire`.
- A hub has one scoper; tiers carry no language.
- `gate.farm.enabled` defaults to false, and `gate.farm.ssh` takes a machine override (`internal/gateslot/template.yaml`).

### Turn 2 — scope and links

Question: does the sender dial the runner in every case?
Recommendation: yes where the runner has a farm user and takes inbound SSH; an own-user runner that takes none dials out over its own SSH session, through a forced-command stdio relay on the sender.
Auto-picked as recommended (ledger Q1, Q2); raised to the parent under Open risks.

### Turn 3 — isolation

Question: one farm user per peer, or one per machine; and how OSL46 serves.
First recommendation: one shared farm user; own-user mode with each runner tented.
After the lens review: own-user mode masks the serving user's home in the runner's mount namespace, since tenter does not enforce on OSL46's kernel.
Auto-picked (ledger Q3, Q4).

### Turn 4 — routing

Question: how a hub routes by language.
Recommendation: a machine-wide keep-off by language row, since slowness is the machine's, and a hub has one row; no local fallback for a kept-off row's tiers that may leave.
Auto-picked as recommended (ledger Q5, Q6).

### Turn 5 — limits, display and first contact

Question: how the serving side names hubs and load, how a farm-only machine shows its runs, and how first contact runs.
Recommendation: hubs by origin repository, a slot cap per peer defaulting to 1; a status record behind `lym farm watch` and the hub view rows; an offer token, carried orch to orch over Slack or pasted.
Auto-picked as recommended (ledger Q7, Q8, Q9).

### Turn 6 — lens review

Every lens returned a report.

- walkthrough 1, bound-breaker 1, interactions F3, F8: the carry-over of today's farm had no machine name and no farm-side acceptance. Fixed: `gate.farm.ssh` keeps its meaning as the first peer, and an existing farm pairing counts as acceptance (D3); no reinterpretation ships.
- walkthrough 2, bound-breaker 2, interactions F1, F2: revoke, `serve off` and caps could not reach a farm-user server. Fixed: a policy file the server rereads per lease (D4); the login removal waits for the setup script, bounded in D1.
- board-scope 1: tenter does not enforce on OSL46's kernel. Fixed: own-user mode masks the home in the runner's mount namespace (D6), checked against the `tenting-na-without-landlock` record.
- walkthrough 7: own-user mode had no RAM root. Fixed: tmpfs mounted in the server's own user namespace (D6).
- walkthrough 6, bound-breaker 3: keep-off failed tiers barred from every farm. Fixed: such tiers run here (D7).
- interactions F7: `beam.gate_host: local` against keep-off. Fixed: `local` wins (D7).
- existing-paths 1: pairing dropped the hub from other farm machines. Fixed: the rule goes (D3).
- existing-paths 2: `gate.farm.enabled` against `gate.farm.peers` and the single-destination listener rules. Fixed: the switch stays master (D3), and the listener judges each peer's forward (D5).
- existing-paths 4, interactions F4, walkthrough 8: start path and mode choice for servers without inbound. Fixed: runner-dials is own-user only, own-user starts only on `serve on --own-user`, and a farm-user machine without inbound is out of scope.
- existing-paths 5: the sender's start path would push a binary to an own-user peer. Fixed: no peer logs in to an own-user machine (D5, D6).
- bound-breaker 5, interactions F5, leanness: wrong D10 reference and two installers. Fixed: own-user server installs under the listener's machine-wide lock (D6); reference removed.
- bound-breaker 6, walkthrough 9: relay hub choice, liveness and pairing order. Fixed (D5).
- walkthrough 3: key created after the offer. Fixed: whichever verb runs first makes it (D1).
- walkthrough 4, bound-breaker 4, interactions F9: pin comparison on the signer and on an unlinked machine. Fixed (D2).
- walkthrough 5, bound-breaker 8: machine mail address. Fixed: the orch carries the token to an orch it knows, or the operator pastes it (D2).
- interactions F6: the chooser saw the whole pool. Fixed: the server reports the peer's cap (D4).
- bound-breaker 7: hub list as a bound, and load on a serving hub machine. Fixed: bound restated (D4).
- bound-breaker 9: wait across peers. Fixed: placement weighs connected peers only (D7).
- bound-breaker 10: PATTERN text dropped settings. Fixed.
- bound-breaker 11: renamed peer. Fixed: `lym peer list` names unknown peer names (D1).
- existing-paths 6: throttle misstated. Fixed: the claim is gone.
- existing-paths 7, walkthrough 10: farm panel and gate-runs page. Fixed (D8).
- interactions F10: the record written by `hubreconcile`. Moot: no reinterpretation ships.
- board-scope 2: D5 against the link ruling. Raised to the parent under Open risks.
- board-scope 3: farm user per peer. Rejected: no change, as the lens says; Q3 stands.
- leanness: auto-mode assumptions, repeated constraints, Scope list, D8 history, revoke test, revoke wording, the `farm-pair-finds-machine-dest` risk. Fixed: trimmed, the revoke test folded into the broad one, and the risk moved to the plan notes.

## Rejected alternatives

- One farm user per peer: more root setup per peer, where a forced command per peer key already gives the server a peer identity no peer can forge.
- Today's farm carrying over with its pairing as acceptance and no approval: neither machine's record would name the other, and no revoke, `serve off` or cap could end it.
- Masking every mount the operator can write in own-user mode: a mount the list misses stays readable to the operator's id, while a subordinate id matches no owner bit anywhere.
- A sysctl read as the own-user start probe: it misses the AppArmor restriction that the real namespace start meets.
- A forwarded port for the own-user link: a stdio relay under a forced command opens no port on the sender and limits the session to one hub's listener.
- Tenting own-user runs with tenter: tenter's file grants are not enforced on a kernel without Landlock ABI 9, such as OSL46's.
- Keep-off per hub through `beam.gate_host`: slowness belongs to the machine and the language, and `farm` there still falls back to this machine.
- Keep-off falling back to this machine when no peer can take a run: it would defeat the setting on the machine it exists for.
- Naming hubs to a server by shortname: a shortname can differ between machines.
- A reinterpretation moving `gate.farm.ssh` into `gate.farm.peers`: the farm-machine record holds no machine name offline, and keeping the key's meaning needs no move.
- Posting the offer automatically as machine mail: the sender knows no hub of the other machine to address.
- Approval on one side only, as `slack-peers.json` pins: the operator asked for approval on both sides.

## Review rounds

### Round 1

- F1: the shared farm user let any peer run any command. Fixed: a forced command per peer key on the serving machine, per-peer directories, releases only (D5, D6).
- F2: the carry-over had no approvals and no end. Fixed: today's farm needs both approvals once (D3).
- F3, F4: own-user runs read operator files outside home, and had no RAM root. Fixed: subordinate ids, and a tmpfs over `/srv` in the server's namespace (D6).
- F5, F6, F7, F8, F12, F13: relay revoke site, serving mode, checks, one session per hub, sshd(8) citation and stray callers. Fixed (D1, D2, D5).
- F9: no step authorized a new peer's key. Fixed: the serving machine renders the setup script, named as the way forward (D5).
- F10: no bound on granting verbs without a tent. Fixed: strand-name refusal and the shell guard, with the gap stated (D1).
- F11, F15, F16, F17, F18, F19: keep-off wait, start probe, policy file owner, install lock, operator's releases, Rationale trims. Fixed (D4, D6, D7, D9).
- F14: a decision for the parent; Open risks keeps it.
- Self-check: the packages stay in the sender's setup script while a peer setup script on the serving machine owns the keys (D5);
  the relay's listing has its own command word; Septim's one-time step names installing its operator's `lym`; strand refusals name a way forward.

### Round 2

- F1: `port-forwarding` let any peer key bind any loopback port with no session. Fixed: `permitlisten` per pinned port of each accepted hub, sshd settings owned by the peer setup script alone, Bounds restated (D1, D5).
- F2: `gate.farm.ssh` had no D1 entry, and stored pairings no fate. Fixed: the entry whose SSH destination matches, else `gate.farm.peers`; earlier pairings dropped, a missing policy approves none (D3, D4).
- F3: the forced command replaced the forward, start and package-probe commands. Fixed: `lym farm entry` command words, sent by the sender in place of bash (D5).
- F4: own-user mode named no install dir or toolchain parent, and the status record no directory. Fixed: under the user state dir, bind-mounted under `/srv`; a status directory per mode (D6, D8).
- F5: keep-off did not reach a peer's runs. Fixed: the server refuses a kept-off row's leases and reports a cap of 0 (D7).
- F6: a peer that refuses every lease held a kept-off run forever. Fixed: a refusal cause past `RedialGrace` counts as unable to take it (D4, D7).
- Self-check: a refusal cause in the queue report in place of a cap of 0, which the wire already uses; the destination match by user, host and port, and its refusals;
  the keep-off row carried in the pairing; the sshd port's source; ways forward for `port`, a refused forward and an earlier-build sender; the D5 criterion over the direct transport;
  own-user stores removed for unapproved peers.

### Round 3

- F7: `permitlisten="localhost:<port>"` matched no forward, since the sender requests `127.0.0.1:<port>`. Fixed: the forward names no listen host, the command in `internal/gatecli/farmssh.go` changes to that form, and the Bound cites sshd(8) `permitlisten` and sshd_config(5) `GatewayPorts` (D5).
- F8: the farm user's entry and server read ports and kept-off rows from the D1 record, which it cannot read. Fixed: the policy file holds per peer its approval, hubs with pinned ports and cap, and per machine the serving switch and kept-off rows; keep-off names its source per mode, and `port` reads the policy file (D4, D5, D7).
- Self-check: `port` reads the policy file alone, since the entry runs only as the farm user; a verb run before the policy directory exists records in the D1 record and names the peer setup script, which writes the file;
  an earlier-build sender's refused forward names installing this build's `lym` (D4, D5).

## Question ledger

- Q1 (auto-pick): the sender dials the runner over SSH as the farm does today. Rationale: operator's Decided, Links.
- Q2 (auto-pick): an own-user runner that takes no inbound connection holds an outbound SSH session to each sender, through a forced-command stdio relay. Rationale: it cannot be dialled; open for the parent under Open risks.
- Q3 (auto-pick, amended in round 1): one farm user per serving machine, shared by its peers, each peer's key held to a forced command naming it. Rationale: a peer identity without a user per peer.
- Q4 (auto-pick, amended in round 1): own-user mode runs each runner as a subordinate id, masks the serving user's home in its mount namespace and mounts its RAM root in a user namespace. Rationale: tenter does not enforce on OSL46's kernel, and the operator's id would match owner bits outside home.
- Q5 (auto-pick): keep-off is machine-wide per language row, or `all`. Rationale: Go is slow on OSL46 only, and a hub has one row.
- Q6 (auto-pick): a kept-off row never falls back here for a tier that may leave, never turns remote runs on, and yields to `beam.gate_host: local`. Rationale: falling back defeats it; the rest are the operator's explicit calls.
- Q7 (auto-pick): the server names hubs by origin repository and caps each peer's slots, 1 by default. Rationale: shortnames vary; a cautious default.
- Q8 (auto-pick): a status record feeds `lym farm watch` and the hub view's `gate-runs` rows. Rationale: one source for both displays.
- Q9 (auto-pick): first contact is an offer token the orch carries over Slack or the operator pastes. Rationale: operator's Decided, Slack.
- Q10 (auto-pick, amended in round 1): today's farm carries over through `gate.farm.ssh` keeping its meaning, once both machines approve each other. Rationale: no config change, and approval on both sides holds for every link.
