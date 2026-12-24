## Goal

One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide

Takes: From the parts before it: gate.farm.listen, gate.farm.transport and gate.farm.ssh with no reader left, and gate.farm.peers read by placement alone.
Delivers: D12: whole. The four keys leave the template with a load warning for each, placement weighs every farm that takes this machine's runs, equal candidates go by machine name, lym gate farm throttle names a farm by its machine name, and each hub with gate.farm.enabled true gets the one mail.
The docs on the split's work as a whole: docs/gate-farm.md as one guide for a tailnet machine, an SSH machine and a WSL farm, and the lines of docs/overview.md and the language guides that name a removed verb or key.
Exports: The config reinterpretation of gate.farm.enabled in internal/gateslot, registered by internal/configreg and run by the hub's reconcile.

## Scope

The part changes these packages:

- internal/gateslot (about 220 changed lines)
- internal/configreg (about 30 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/peercli (about 30 changed lines)
- internal/hubview (about 20 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/hubgeom (about 20 changed lines)
- cmd/lym (about 30 changed lines)
- lymnet/farmcore (about 60 changed lines)
- docs (about 350 changed lines)

## Decisions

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
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - creel-post-help-names-operator-machine (class scope, severity MEDIUM, open in rounds 1)
  - dropped-unnamed-peer-assertion-no-trailer (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D12: the config tests cover the four retired keys kept in the file, warned of and unread, and the one mail per hub.
- Review: D14 `docs/gate-farm.md` describes the opt-in for a tailnet machine, an SSH machine and a WSL farm,
  and names no removed verb or key.
- Review: D2 no code, message or default names one of the operator's own machines.

## Rulings

<!-- lym:ruling arbiter-r1-d157ab -->
- Ruled by arbiter on 2026-12-24, on finding F2, at round 1 at Code-Bouncer of run farm-hub-one-switch: Keep the test as it is and accept the dropped assertion without a Loosened-Check trailer; D12 retires the hub's peer list, so a hub that does not name the peer no longer exists as a case.
<!-- /lym:ruling arbiter-r1-d157ab -->
