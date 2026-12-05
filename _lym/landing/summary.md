# Refuse a hub without tier0 at run start; route agents past its refusal

A hub whose gate config declares no `gate.tiers.tier0` refuses every `lym gate test` call, since tier0 is the tier every call without `--tier`, `--upto` or `--gate` runs.
Runs on such hubs reached that refusal only when an agent first tried to run a test.
The refusal named only `lym config gate` from the prime,
so an agent that cannot edit hub config had no sanctioned route and finished with its tests compiled but never run.

## What changes

- **Run start.** Every loom run's Preflight row now runs a gate config check before any agent row.
  It refuses a hub that declares gate tiers but no `gate.tiers.tier0`,
  so the run stops before an agent spends work it cannot test.
  The stuck reason carries the command that declares the tier.
- **The `lym gate test` refusal.** It now names `gate.tiers.tier0`, the `lym config gate --set 'tiers.tier0={command: ..., all_targets: ..., timeout_min: ..., counter: ...}'` command to run from the prime, and a route for a session that is not the prime:
  report status FAILED naming `gate.tiers.tier0` to its parent, and run no test any other way.
- **`gateslot.Config.RequireTier0`** holds the refusal of a config that declares tiers but no tier0.
  `Config.Gate` now gives that refusal, which names the set command, and the Preflight check reuses it.
  `gateslot.Tier0SetCommand` renders the command for both texts.

## Design decisions

- **A hub that declares no tier at all keeps starting runs.**
  The gate config's rule that a fresh hub with no tests yet runs its gate keys with lints alone stays.
  Refusing such hubs at run start would have undone that rule and needed tier0 added to many test fixtures.
  Agents on such a hub still meet the reworded `lym gate test` refusal, which now gives them their route.
- **An absent `gate.yaml` passes the Preflight check.**
  Every gate call refuses it with its own way forward, and a run outside a hub may hold none.
  Any other load failure stops the row, since every gate call of the run would meet it too.
- **The check runs for every loom recipe**, after the drift check and before the hardener check, because every recipe holds agent rows whose instructions run `lym gate test`.
- `internal/loomcli/wiring.go` sits at its file-length ceiling, so the check lives in its own file, `internal/loomcli/preflightgate.go`, and the wiring adds no net line.

## Tests

- `gateslot`: a `RequireTier0` table covers a hub with tier0, a hub with no tier and a hub with tiers but no tier0, the last pinned to the exact refusal.
  The `Gate`, `MeasureCall` and `TierList` rows for a hub without tier0 assert the new refusal.
- `gatecli`: the planner's no-tier0 row pins the reworded refusal exactly, and the integration row for a hub with no tier checks it names the set command and the route to the parent.
- `preflightshed`: rows cover a failing gate check's stuck reason and the drift check's precedence over it.
- `loomcli`: the default-config wiring test asserts Preflight gets the gate check, which passes over a hub with no tier and refuses one that declares only tier1.

## Merge danger

**Door:** two-way
**Blast radius:** preflight
