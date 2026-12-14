# Throttle a farm machine for a while from one verb or reed's status bar

A farm machine can also be the operator's desktop.
Holding it back used to mean editing `gate.farm.slots` and `gate.farm.tier_parallel` by hand.
That edit stayed in force after it was needed and doubled every whole-tree tier2 call.
This change adds a throttle that ends by itself, is kept as machine state rather than config, and shows on reed's status bar, where a click toggles it.

## What changes

- `lym gate farm throttle on [--for <duration>] [<farm machine>]` holds a farm machine at one run slot and `-p=2` for every tier this machine sends there.
  It covers every hub on this machine and lasts until `--for` runs out (4h by default) or `lym gate farm throttle off` ends it.
  `lym gate farm throttle status` lists each paired farm machine, whether it is throttled and when the throttle ends.
- The throttle lives in `farm-machines/<host>-<port>/throttle.json` under the per-user lym state directory, next to the existing farm machine record.
  Ending it leaves no config behind, and `gate.farm.slots` and `gate.farm.tier_parallel` still apply while no throttle is on.
- While a throttle is on, a gate call's placement changes three ways:
  - the machine choice treats the farm as having one slot;
  - a wait for the farm first takes `throttle-slot.lock` in that farm machine's directory, which the lease holds until it is released, so this machine runs one farm run there at a time;
  - the farm run takes a parallel of 2 for its `{parallel}` and for any `GOMAXPROCS` its env sets.
- A run placed under a throttle stores `throttled_until` in its placement record, and its summary line says `farm-throttled` after its host.
  The summary-line readers match `.*` over that span, so they still parse the line.
- Reed's status bar shows a farm field on line 2, before the sync field, for a hub that a farm machine on this machine is paired with.
  The field says `farm up` or `farm down`, the prime's `beam.gate_host`, and `throttled to <time>` while a throttle holds, and it is lit yellow while throttled.
  The watchdog computes it (`gatecli.FarmBarLine`) and pushes it into the server-global `@lym_farm_status` together with the sync field.
  A click runs `lym gate farm throttle on`, or `off` while the field shows a throttle, from the session's run directory.
  It then shows the outcome on the clicking client's bar, the same way the other toggles do.
- `docs/gate-farm.md` gains a "Throttling a farm machine for a while" section.
  The reed bar docs (`internal/reedengine/bar.go`, `doc.go`), `internal/gatecli/doc.go` and `docs/overview.md` describe the verb and the field.

## Design decisions

- **The one slot is enforced on this machine, not on the farm server.**
  The farm server's slot count changes only when the server restarts, and a start that asks for fewer slots joins the running server and keeps its count.
  So the throttle is a lock file per farm machine that every hub on this machine shares.
  This matches the requirement's scope, "every hub on this machine".
  Runs that other machines send to the same farm are not limited.
  A wait for the lock polls once per choice period and stops waiting once the throttle ends.
- **A farm machine is named by its paired directory.**
  The name is `<host>-<port>` of its SSH destination, as `lym gate farm throttle status` lists it, or just the SSH host when no other paired machine shares that host.
  A hub's farm machine is found through the existing `machine.json` records that list the hub, so a gate call or the watchdog runs no `ssh -G`.
  If a hub is listed under several farm machines, for example after it paired with a new one, it counts as throttled while any of them is.
- **The machine name can be left out inside a hub.**
  The requirement allows leaving it out when one farm machine is paired.
  Inside a hub, the verb also defaults to that hub's own farm machine.
  This is what lets the bar's click work when several farm machines are paired: the click runs in the session's worktree and names no machine.
- **The field sits on line 2 with the other hub-wide field**, the sync field, and not on the toggle line.
  It appears only for a hub paired with a farm machine on this machine.
- **The status listing is a `status` leaf, not the bare `lym gate farm throttle`.**
  The requirement asks for the bare verb to print the status, but every command group in the CLI prints its help when called bare and answers a mistyped leaf as an unknown subcommand.
  `throttle` keeps that shape, and its `status` leaf prints the listing.
- The bar's click line and the `on`/`off` verbs share reed's constants (`FarmThrottleVerb`, `FarmThrottleOnVerb`, `FarmThrottleOffVerb`, `FarmThrottledWord`).
  So the click always runs the same verb as the terminal, with hidden `--socket`, `--tmux` and `--client` flags so it can redraw the bar.

## Tests

- `internal/gatecli/farmthrottle_test.go` covers picking a farm machine by name, by SSH host or by the hub's pairing, including the refusals.
  It covers setting, listing, expiring and ending a throttle through the records in a temporary state directory.
  It checks that the slot lock admits one holder, that a waiter stops when its context ends or the throttle ends, and that the lock can be taken again after release.
  It also checks the text of the farm field.
- New rows: `TestFarmTierRun` (a throttle beats the tier's own entry), `TestTierSummaryLine` (the `farm-throttled` marker), the bar push (the farm field set alone and together with the sync field), and the click binding and click line of the farm field.

## Merge danger

**Door:** two-way
**Blast radius:** gate
