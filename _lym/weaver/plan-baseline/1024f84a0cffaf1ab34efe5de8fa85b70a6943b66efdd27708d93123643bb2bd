# Card 13 — docs-glossary-pattern

**Create:**
- `pattern/PATTERN-peer-join.md`

**Edit:**
- `PATTERN.md`
- `pattern/PATTERN-gitrepo-client-boundary.md`
- `pattern/PATTERN-owner-machine.md`
- `pattern/PATTERN-agent-addressing.md`
- `pattern/PATTERN-tent-exits.md`

**Prosa:**
- `//docs/gate-farm.md`
- `//docs/overview.md`
- `//docs/rust-hub.md`
- `//docs/languages.md`
- `//internal/heddleengine/glossary.md`
- `//internal/heddleengine/glossary-core.md`

**After:**
- `12-peer-join`

**Intent:** D18's docs and glossary lines, the declared `PATTERN-peer-join` entry with its background, and the four shortened entries the parent's `changes` decisions of 2026-12-18 declare, which make room for it under the headroom line.

`docs/gate-farm.md`: Pairing and Peers describe `lym peer start` on each machine, discovery on the tailnet (the peer service reads `tailscale status`, listens on the discovery port on its tailnet addresses alone, answers only machines of the operator's own tailnet user, skips tagged nodes, and in a WSL distribution listens behind the port proxy and is dialled by the other machine), the pending offers and their bounds, the pairing code and the one yes of `lym peer approve <machine>` on each machine with what it shows (hubs by origin, packages, slot cap, the release key it pins), the root steps run once and again only for a package a hub adds after approval, a changed SSH port or a later lym, the restart after a reboot, and slots from the approval;
it drops the setup script rerun after each approval and every remaining mention of `gate.farm.slots`, and keeps the token flow (`lym peer offer` with `--ssh`, `lym peer approve --offer`) as the path off a tailnet (D17), for tagged nodes and for two WSL distributions;
Releases over the peer links says the peer service carries releases both ways between linked machines, so a farm-user machine with no hub takes the operator's deploys, and that no release travels until both trust one key.
`lym peer join` is described as the orch's groundwork verb.
`docs/gate-farm.md`'s passage on the OS packages of `gate.farm.packages` and the toolchains' libraries, `docs/rust-hub.md`'s sentence on `gcc` and `libc6-dev` and `docs/languages.md`'s line on `system_packages` say that an approval carries those packages into the peer setup script, which `lym peer start` prints, and no longer send the operator to install them by hand with `sudo apt-get install`.
`docs/overview.md` names the network module, `lymnet`, with the farm as its first consumer, and the new packages `tailnet` and `peerservice` beside `peerengine`.
`glossary.md` gains D18's three lines, word for word, each in its alphabetical place: **network module**, **pairing code** and **peer service**.
`glossary-core.md` gains the **pairing code** and **peer service** lines, word for word as in the glossary.

`pattern/PATTERN-peer-join.md` is the entry's background: its clauses and what holds each:
discovery only on tailnet addresses, granting nothing: `TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser`, `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` and `TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`;
only the operator's yes to the pairing code approves, per hub: `TestPeerVerbs`' approve rows, `TestBothMachinesDeriveTheSamePairingCode` and the strand and tent refusals;
farm keys only through sshd's `AuthorizedKeysCommand` for the farm user: `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`;
a root step never runs a file the farm user can write: `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`.
It names the WSL bound (the port proxy hands every connection from the host's address, so the user check does not hold there) and the token flow past it.

`PATTERN.md` first replaces four entries' lines with the shortened lines the decisions declare, each in its place, before it gains the new entry, so the overview shrinks by 368 bytes before it grows by 355:

```
- `PATTERN-gitrepo-client-boundary` — Running git or writing remote-tracking refs: via gitexec/gitrepo; lym hooks only, no repo programs; only gitrepo/dotgit parse git output; fetch/pull/push under the remote-refs lock. (test) — [background](pattern/PATTERN-gitrepo-client-boundary.md)
- `PATTERN-owner-machine` — Starting, resuming, pushing or landing a run, or picking a pair's parent: only on the entry's owner machine, read via hubgeom's `ParentOf`; after absence, a catch-up from origin first. — [background](pattern/PATTERN-owner-machine.md)
- `PATTERN-agent-addressing` — Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for a trusted hub's or approved machine's orch. (test) — [background](pattern/PATTERN-agent-addressing.md)
- `PATTERN-tent-exits` — Reaching out of a tent: network only via tenter's proxy; no lym credential readable; Slack within creel's daily budget; mail to untented strands only to its own hub's orch; no GitHub write but the host's `webster-reset` push. (test) — [background](pattern/PATTERN-tent-exits.md)
```

Each dropped clause moves, unchanged in force, into its entry's background file as a rule of its own:
`PATTERN-gitrepo-client-boundary.md` keeps raw git where pinned, the git shim's scope (agent git and hooks), the freeze while a `git_check` start runs, and that fabric parses no git output;
`PATTERN-owner-machine.md` keeps that a Finalize past its merge counts, that the owner is read through Bolt's machine registry beside `ParentOf`, and that a loom pusher reconciles first;
`PATTERN-agent-addressing.md` keeps the sender confirmation across hubs, the orch-to-orch Slack relay across machines and the tented-to-untented rule, which `PATTERN-tent-exits` also keeps;
`PATTERN-tent-exits.md` keeps that the proxy's routes hold the tokens and the exception of an older lym's mid-session credential write.
Each background file's list of what holds its clauses is unchanged, since every clause keeps its test.

`PATTERN.md` then gains the entry under `## Shed and loom`, after `PATTERN-gate-farm`:

```
- `PATTERN-peer-join` — Joining a peer: discovery only on tailnet addresses, granting nothing; only the operator's yes to `lym peer approve`'s pairing code approves, per hub; farm keys only via sshd's `AuthorizedKeysCommand` for the farm user; a root step never runs a file the farm user can write. (test) — [background](pattern/PATTERN-peer-join.md)
```

**ImpactSummary:** Docs, two glossaries, one new PATTERN entry with its background and four shortened entries whose detail moves to their backgrounds; no code changes.
