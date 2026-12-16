## Goal

Placement across connected peers, and keep-off by language row

Takes: The decision record's D7 whole, on peer-ssh-entry-link's listener holding one connection per peer and peer-link-core's refusal cause with the time it was first reported.
Delivers: `auto`, `farm-first` and `farm` over this machine and every connected peer the hub names, ties broken by `gate.farm.peers` order, the next connected peer tried before this machine; `lym peer keep-off <row>|all` and `--remove` writing the D1 record and the policy file, refused like `approve` and denied by the shell guard; the pairing naming the hub's `gate.scoper` row; the server refusing leases and a row-less pairing for a kept-off row, with a Provision down cause and a refusal cause; no local fallback for a kept-off row, a refusal past `RedialGrace` counting as unable to take the run, and the failure cause with its way forward; `RunBar` tiers, `beam.gate_host: local` and a switched-off hub running here; `lym peer list` naming each hub and beam keep-off does not move.
Exports: placement facts over a list of peers in `internal/farmcore`, read by `internal/gateslot`'s chooser here; `lym peer keep-off`, called by the operator from a shell; the pairing's row field, written by `internal/gatecli` and read by `internal/farmserve` here.

## Scope

The part changes these packages:

- internal/farmcore (about 650 changed lines)
- internal/gateslot (about 450 changed lines)
- internal/gatecli (about 350 changed lines)
- internal/peerengine (about 120 changed lines)
- internal/peercli (about 120 changed lines)
- internal/farmserve (about 200 changed lines)
- internal/farmwire (about 30 changed lines)
- internal/shellguard (about 30 changed lines)

## Decisions

### D7 — Placement chooses among this machine and every connected peer, and a machine can keep a language off itself

`auto` compares the expected finish on this machine and on every connected peer the hub names, with today's margin, and breaks a tie inside the margin by `gate.farm.peers` order.
`farm-first` takes the first connected peer in that order with a free slot; `farm` waits for any connected listed peer.
Outside keep-off, placement weighs connected peers alone, so a peer that is down costs no dial wait; when a peer cannot take a run, the next connected peer is tried before this machine.
`lym peer keep-off <row>|all` records in the D1 record, and in D4's policy file, the language rows whose gates never run on this machine, for its own hubs and its peers' alike; `all` covers every row.
A server refuses every lease of a hub whose language row the serving machine keeps off, read from the hub's `gate.scoper` row, which the pairing names beside the origin,
against the kept-off rows of D4's policy file on a farm-user machine and of the D1 record on an own-user machine;
while any row is kept off, it refuses a pairing that names no row.
It answers the listener's Provision with a down cause naming the keep-off and reports that listener a refusal cause as D4 does, so a peer's placement treats this machine as unable to take that hub's runs.
A hub whose `gate.scoper` names a kept-off row places every tier run that may leave the machine on its peers alone, with no fallback here.
Such a run waits for a free slot on a connected listed peer, and for a listed peer the listener still expects within its first-dial or redial grace (`FirstDialGrace` and `RedialGrace` in `internal/farmlisten`).
A connected peer that has reported a refusal cause, D4, for longer than `RedialGrace` counts as unable to take the run, so a short `serve off` holds runs and fails none.
Such a run fails only when no listed peer that can take it is connected or expected, with a cause naming the way forward:
each connected peer's refusal cause and the step on that peer, `lym peer serve on`, its approval or its own keep-off removal; connecting a listed peer; or `lym peer keep-off --remove <row>` here.
A `farm` run fails the same way, with a cause that names no keep-off here.
A tier that `RunBar` in `internal/farmcore/placement.go` keeps off every farm, by its counter, its memory cap or `gate.tiers.<t>.farm: false`, still runs here.
`beam.gate_host: local` wins over keep-off for its beam's runs, and a kept-off row never turns remote runs on: a hub with `gate.farm.enabled` off or no peers runs here.
`lym peer list` names each hub and beam keep-off does not move.

Rationale: the operator asked for Septim first, for any machine to run another's gates, and for a machine to keep every gate off itself.
Go is slow on OSL46 and its other languages are not, which is the machine's property, so keep-off is per machine and per row; a hub names one row through `gate.scoper`, and tiers carry none (`internal/langtable/languages.yaml`).

Bound: keep-off moves a run only to a peer D3 already allows for the hub.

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
  - auto-run-waits-for-down-peer (class scope, severity MEDIUM, open in rounds 1)
  - draining-listener-fails-no-local-run (class design, severity MEDIUM, open in rounds 1)
  - farm-docs-describe-old-placement (class consistency, severity MEDIUM, open in rounds 1)
  - farm-setting-comments-promise-fallback (class consistency, severity MEDIUM, open in rounds 1)
  - further-farm-user-peers-never-get-row (class scope, severity MEDIUM, open in rounds 1)
  - help-and-package-docs-contradict-placement (class consistency, severity MEDIUM, open in rounds 1)
  - one-failed-request-rules-peer-out (class design, severity MEDIUM, open in rounds 1)
  - peer-list-names-wrong-hubs-and-beams (class design, severity MEDIUM, open in rounds 1)
  - peer-without-history-weighs-zero (class design, severity MEDIUM, open in rounds 1)
  - throttle-follows-hub-not-peer (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D7: tier0 table rows in `internal/farmcore/` pin placement: peer order on a tie, the next connected peer when the first cannot take a run, no local fallback for a kept-off row,
  a barred tier of a kept-off row running here, `beam.gate_host: local` winning, a kept-off row with the switch off running here,
  a row the serving machine keeps off keeping a peer's run of that row off it,
  and a kept-off run failing with its way forward when every connected listed peer has reported a refusal cause past `RedialGrace`.
