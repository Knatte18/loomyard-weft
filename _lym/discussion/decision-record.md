## Goal

The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs

Takes: The decision record's D8, D9 and D10 whole, D5's step of the peer setup script that makes D8's status directory, and the work of every earlier part of this project, which `docs/gate-farm.md` describes.
Delivers: The server's status record of peer runs in a `lymdirs` directory per mode, masked from every runner; `lym farm watch` rendering it at most once a second; the peer setup script making the status directory and, on a farm-only machine, keeping a `lym farm watch` window beside the `lymfarm SSH` window; the hub view's `gate-runs` panel grouping peer runs by sending machine and hub and its farm panel listing the D1 record's peers. Release frames over every peer link in both directions, a peer of another build taking no runs. `docs/gate-farm.md` on peers as D10 lists, and the **peer** and new **farm** lines in `internal/heddleengine/glossary.md` and a **peer** line in `glossary-core.md`.
Exports: the status record writer, called by `internal/farmserve` at every peer-run change here; its reader, called by `lym farm watch` and `internal/hubview` here; the `lymdirs` status directory names, read by the writer and the peer setup script here.

## Scope

The part changes these packages:

- internal/farmserve (about 600 changed lines)
- cmd/lym (about 60 changed lines)
- internal/hubview (about 350 changed lines)
- internal/peerengine (about 70 changed lines)
- internal/lymdirs (about 30 changed lines)
- internal/farmlisten (about 450 changed lines)
- docs (about 350 changed lines)
- internal/heddleengine (about 15 changed lines)

## Decisions

### D8 — The serving machine shows what it runs for peers

The server writes a status record of its peer runs on every change: per run the sending machine, its hub, the tier, the slot, the start time and the sender's expected duration.
It sits outside the install dir and the RAM root, in a directory `lymdirs` names for each mode, and every runner masks it.
In farm-user mode the peer setup script makes that directory, D5, owned by the farm user with mode 0755, so the farm user writes it and the operator reads it.
In own-user mode it lies under the operator's user state dir with mode 0700, the server makes it at its start, and the runner's home mask covers it.
`lym farm watch` shows it in a terminal, one row per run, with elapsed time against the expected duration as its progress, refreshing at most once a second.
On a farm-only machine the setup script keeps a window open running `lym farm watch`, beside the `lymfarm SSH` window of today.
On every hub page the hub view's `gate-runs` panel adds the same rows as one group for peers, labelled with the sending machine and hub, since they belong to no hub here;
its farm panel lists the D1 record's peers beside the farm machines.

Rationale: the operator asked a farm-only machine to keep a window showing which machine and hub runs which gate and how far each has come, and the gate-runs panel to show the runs other machines send here.

### D9 — Releases travel over every peer link, both ways

Every peer link carries releases with `farmwire`'s release frames of today, in both directions, so a deploy on Neve reaches each machine linked to it, directly or through a peer that holds it.
A peer whose build differs from this machine's verified release takes no runs, as a farm of another build does today.
On a farm-user machine a link reaches the farm user's server; the operator's own `lym` there takes releases over its own hubs' links, and with no such hub the operator installs it by hand.

Rationale: the operator asked every linked machine to run the same lym, deployed from Neve over the links; the signed release, the receiver's install and the farm's side are built (2a08bab77, 13b212e45).

### D10 — Docs follow the change

`docs/gate-farm.md` describes peers: approval on both sides, the offer, the hub keys, the serving side's limits, the forced-command logins and the peer setup script,
the runner-dials link, own-user mode and its subordinate ids, keep-off and the watch window.
`internal/heddleengine/glossary.md` gains the **peer** line and the new **farm** line of D1, and `internal/heddleengine/glossary-core.md` gains a one-clause **peer** line.

Rationale: the operator and agents name these machines by the glossary.

### Added after Discussion (arbiter, 2026-12-15): OSL46's user-namespace settings stay unchecked; the start probe decides

Decision: D6 accepts the gap that OSL46 may serve no peer in own-user mode: the record asks for no measurement on OSL46 before the plan. The design does not rest on OSL46's settings. Own-user mode's start probe, D6, is the real runner-namespace start, so it meets kernel.unprivileged_userns_clone, kernel.apparmor_restrict_unprivileged_userns, a missing subordinate range and a missing newuidmap/newgidmap alike. It refuses own-user mode where any of them blocks the start, names each as what to check, and never runs a peer's run unmasked. Keep both Open risks lines on OSL46 (user namespaces; subordinate ranges and the uidmap package) as they stand. No reviewer re-raises the unchecked OSL46 settings as a finding, and the D6 acceptance criterion's probe-refusal rows are the proof.

Rationale: The board entry's operator decision (2026-12-15) says OSL46 can serve peers with no user added, and makes it no condition that OSL46 does serve. No run agent can read OSL46's settings from Neve. A probe that refuses safely keeps every bound of D6 true whatever those settings are, so the only cost of the gap is that OSL46 may serve no peer until its operator changes them, which the Open risks lines already state. Ruling finding F14 (osl46-userns-settings-unchecked).

### Added after Discussion (parent, 2026-12-15): OSL46 user-namespace check is an accepted gap

Decision: F14: accept the gap that OSL46 may serve no peer in own-user mode; keep the Open risks line. No probe of OSL46's userns settings is part of this task.

Rationale: Operator, 2026-12-15 (task body, Decided section): OSL46 serving is a later decision and need not be settled now; the Open risks line already records the doubt.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 1)
  - F2 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - farm-user-server-misses-release-follow (class decision, severity MEDIUM, open in rounds 1)
  - summary-door-two-way-should-be-one-way (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D8: a tier0 test pins that the status record renders as `lym farm watch` rows and as `gate-runs` rows labelled with the sending machine and hub.
- D9: a tier1 test pins that a release offered over a peer link in the direction away from the deploying machine installs on the receiver.
- D10: Review: `docs/gate-farm.md` describes approval on both sides, the offer, `gate.farm.peers`, the serving limits, the forced-command logins and the peer setup script,
  the runner-dials link, own-user mode and its subordinate ids, keep-off and `lym farm watch`.
- D10: Review: `internal/heddleengine/glossary.md` holds the **peer** line and the new **farm** line, and `internal/heddleengine/glossary-core.md` a **peer** line.

## Rulings

<!-- lym:ruling arbiter-r1-e1f1b8 -->
- Ruled by arbiter on 2026-12-16, on finding F3, at round 1 at Code-Bouncer of run peer-watch-release-docs: Accept the gap. A farm user's server takes a new lym only from a caller's push or the next run of the peer setup script, as docs/gate-farm.md states. A farm-user server that follows the operator's verified release is left to a later task.
  Follow-up work outside the run, filed as the board note peer-watch-relea-followup-e1f1b8 (Farm-user server follows the operator's verified release).
<!-- /lym:ruling arbiter-r1-e1f1b8 -->
