---
format: 5
approved: false
language: go
---

# Plan: Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode

This part of the hub view makes the Now layout act.
Every action runs one `lym` verb as the operator's child through a fixed action table (D9), and the server holds its re-exec and idle exit while an action is in flight (D1).
The header (D10), the farm panel (D8), the inbox's actions (D11), a run another machine owns (D3) and dev mode (D15) follow.
The supporting exports land first: runproc's `view-action` role and record removal, gateslot's throttle reader, hubgeom's autonomy setter, dobbyengine's gate host overrides, fabricengine's push age, and the anchor move's wait.

## Card Index

1 — runproc-view-action-role — runproc gains RoleViewAction and Remove for a waited child's record
2 — gateslot-farm-throttle-reader — the farm throttle record's reader moves into gateslot; gatecli lists a hub's farm machines
3 — hubgeom-autonomy-setter — the autonomy buttons' setter moves into hubgeom, taking its caller's location and why and handing back the child's pid
4 — dobbyengine-gate-host-overrides — dobbyengine lists the places whose own beam.gate_host overrides the prime's
5 — fabricengine-origin-push-age — fabricengine reads the time of the fetched tip of a run's records branch
6 — anchor-waits-for-view-actions — lym fabric anchor's move waits while an owner it ends holds a live view-action record
7 — hubview-action-runner — the action table, child runner, end action and lifecycle hold, with the inbox's actions
8 — hubview-header-and-switches — the header H1 to H5 with the autonomy and tenting switches
9 — hubview-farm-panel — the farm panel with its throttle, farm and placement switches, tiled in the Now layout
10 — hubview-runs-owned-elsewhere — a run another machine owns shows its pushed records and push age, its actions disabled
11 — hubview-dev-mode — --dev on serve and open, the dev directory's files, the POST refusal and the switch between modes

## Shared Decisions

- **hubview stays told its paths.**
  Every read or write that needs the prime's location is a seam on `Hub` that viewcli builds: `Prime` and `WorktreeOf` (card 7), `ReadHeader` and `SetAutonomy` (card 8), `ReadFarm` (card 9).
  `internal/hubview` imports no `internal/lymcwd`, `internal/hubgeom` or engine package directly (PATTERN-cwd-resolution, PATTERN-shuttle-provider-seam); the `internal/runproc` it calls imports `lymcwd` for `HubOwner` alone, which resolves no location.
- **One action table.**
  Cards 8 and 9 add their rows to card 7's `actionTable`; every child runs through `Server.runAction` with `childEnv`, its own group, a `runproc` record of role `view-action` and one waiting goroutine.
  The autonomy switch alone runs in process, through `hubgeom.SetAutonomy`, whose `lym config` child registers nowhere; its pid is named on the switch, in the closing 409 and in dev mode's waiting note.
  Every switch and item with a running child shows it as running and offers the end action, the autonomy switch its pid instead.
- **One hold for every exit.**
  The re-exec, the idle exit and a stop (SIGTERM, as `lym view open` sends on a switch of mode) all mark the server closing under the lifecycle lock and wait until no action is in flight (card 7).
- **Tests that hold a child in flight** take the hub's board write lock, under which every `lym config` write of a hub-wide module runs (`internal/configcli`'s hub commit).
  They make the child refuse by writing bytes that do not parse as YAML over the module's hub file before they free the lock, so the child's write fails at the parse; a file that parses but does not load would not refuse it, since a load failure the file held before the write is no new failure (`internal/configcli/configcli.go:429-431`).
  No stand-in replaces a `lym` verb.
- **The farm panel's test** writes the farm machine record a pairing leaves (`farm-machines/<name>/machine.json`, listing the hub) into its own state home, as gatecli's throttle tests write it, since pairing needs an SSH farm machine.
- **Test tiers.**
  The acceptance criteria name tier1 tests of the built binary; each lands on the card that adds the behaviour, in package `viewcli` with the shared `startBuiltServer` and `postAction` of card 7.
  The tier0 additions (cards 1, 2, 4, 6, 7, 9, 10, 11) add about 0.6 seconds to one tier0 run together, within the plan tier0 budget of 60 seconds.
- **Docs ride with the code.**
  Each hubview card writes its part of `docs/hub-view.md`, its URL table rows included; card 7 updates `pattern/PATTERN-daemon-wakeups.md`'s hub view bullet, and card 4 `pattern/PATTERN-config-layers.md`'s list of one-place readers.
