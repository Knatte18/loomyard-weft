## Goal

The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table

Takes: The Sketch's decision record and lymnet-farm-layer's farm server in lymnet. Code facts the record does not state: the pool is sized once at start from `-slots` (cmd/lym/farm.go:362 and :375, farmserve serve.go:146 DefaultSlots, newScheduler at serve.go:369); the handoff carries farmwire.Handoff{Slots} (handoff.go:54) and the entry forwards SlotsFlag (entry.go:157); handoff.go:183 drains and restarts a farm that offers fewer slots; gate.farm.slots is FarmSlotsKey in internal/gateslot/keynames.go:75, declared in gateslot/config.go:332 and :565 and template.yaml:102, read in gatecli pair.go, farmthrottle.go, farmssh.go, farmdoc.go and farmroute.go, and listed in configreg_test.go:299 and configcli_test.go; the move table is configengine.Spec.CrossMoves (internal/configengine/layers.go:112-133), applied by hubreconcile, with no entry for the key today.
Delivers: D14 whole: the server's pool is the sum of the policy's caps, read at every lease and resized live, its queue report carrying the current pool; the handoff carries no count and the start no longer drains for fewer slots; gate.farm.slots removed from every layer through a CrossMoves entry in gateslot's spec, never a silent drop; `lym peer approve` prints the sum of the caps beside the server's default count for its threads; gate.farm.tier_parallel and `lym gate farm throttle` unchanged.
Exports: The pool-from-policy sizing and the queue report's pool field, called by the farm server and read by gatecli's farm route in this part; the CrossMoves entry, applied by hubreconcile in this part.

## Scope

The part changes these packages:

- lymnet (about 350 changed lines)
- internal/gateslot (about 120 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/configreg (about 10 changed lines)
- internal/configcli (about 30 changed lines)
- internal/peercli (about 60 changed lines)
- cmd/lym (about 40 changed lines)

## Decisions

### D14 — Slots come from the approval alone

A peer's `--slots` cap is the one count of its runs on the farm.
The farm server's pool is the sum of the caps of the peers it serves.
It reads that sum from the policy at every lease and resizes its pool live, and its queue report carries the current pool.
`gate.farm.slots` is removed from every layer, machine layers included, through `hubreconcile`'s move table.
The handoff carries no count, and the start no longer drains and restarts a farm that offers fewer slots.
`lym peer approve` prints the sum of the machine's caps beside the server's default count for its threads.
`gate.farm.tier_parallel` and `lym gate farm throttle` stay.

Bound: a sum above the machine's threads is the operator's choice, named but never refused.

Rationale: the seen override of `gate.farm.slots` on the hub machine capped the farm below the approved slots.
The server sizes its pool once at start today, which would keep an old sum after an approval.

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

### Added after Discussion (parent, 2026-12-18): farm.slots leaves through a drop entry; machine layers retire it

Decision: Add a drop form to the cross-module move table: a CrossMove of module gate, key farm.slots, marked Drop, applied on every reconcile to the hub base, worktree and local layers. Retire farm.slots in gateslot's RetiredKeys as CategoryMachine, so a machine file that still holds it loads with a warning and no loader reads it. No reconcile touches a machine file; the warning names lym config gate --layer machine --unset farm.slots. Scope widens to configengine, configsync and yamlengine for the drop form, and hubreconcile only where it registers the entry. D14's machine-layer clause and the tier0 acceptance line read accordingly: the machine layer is covered by the retirement, not by the move table.

Rationale: It keeps PATTERN-config-layers' Machine layer clause intact, and an explicit Drop entry is still a move table entry, not a silent drop, as the Constraints line asks. The key is already unread, so a leftover machine value costs one warning. The alternative changes a PATTERN entry.

## Constraints

- PATTERN-gate-farm's sandbox, never-root and both-sides-approve clauses keep holding; D8's keys command, which sshd runs as the farm user and never as root, and D9's root steps state how.
- PATTERN-lym-release holds on every channel a release travels, the peer service's included (D16).
- PATTERN-cli-cobra: `lym peer start` and `lym peer join` are cobra commands of `internal/peercli`; the peer service and the keys command are `lym farm` modes run ahead of the root.
- PATTERN-config-layers: `gate.farm.slots` leaves through a move table entry, never by a silent drop.

## Auto-mode assumptions

- D6: the entry's container is read as an unprivileged namespace container.
- D12: a machine that only serves finds peers through the peer service in place of an orch.
- D10: the Windows restart is a task at the operator's logon.
- D14: a farm server's pool is the sum of its peers' caps.
- D9, D13: a hub's OS packages are approved with the hub.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - empty-pool-grants-zero-slot-run (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D14: a farm server serves each peer up to its approved cap, grows its pool when an approval raises the sum and reports it, and a handoff carries no slot count; `tier1`.
- D14: the move table drops `gate.farm.slots` from a hub layer and a machine layer on reconcile; `tier0`.
