# Place tier runs over connected peers; keep a language row off a machine

A hub's tier runs now weigh this machine and every connected peer that `gate.farm.peers` names, not one chosen peer.
A machine can also keep a language row off itself, for its own hubs and its peers' alike, with `lym peer keep-off <row>|all`.

## Placement over peers

- `internal/farmcore/route.go` holds the new pure decisions, tested as table rows:
  - `DecideRoute` takes each listed peer's standing and gives the run's route: weigh, wait, run here, or fail.
    A peer's standing is up, expected to dial, refusing (within or past `RedialGrace`), or failed for this run.
  - `PickMachine` picks among the candidates' expected finishes.
    A later peer takes a run from an earlier one only by `MoveMargin`, so a tie inside the margin goes by `gate.farm.peers` order.
    `farm-first` takes the first peer with free slots.
    The margin moved here from `gateslot`.
- `gateslot.ChooseMachine` takes `Placement.Farms`, one queue per candidate peer in order, and hands the finishes to `farmcore.PickMachine`.
  `Placement.LocalBarred` drops this machine as a candidate.
  `Choice` and the run record's `ChoiceRecord` name the peer weighed.
- In `gatecli`, `placeTier` reads one listener view per live peer and asks `DecideRoute` each choice period.
  When a peer's lease request fails, that peer is marked failed and the next connected peer is tried before this machine.
  A request lost to a redial is still made again on the same peer.
  A connected farm's refusal now comes back as `*farmRefusal`, which carries when the refusal was first reported.
- With this machine as a candidate, a down peer costs no dial wait unless no peer is up, and then only up to today's bound.

## Keep-off

- `peerengine` records `kept_off` in the machine's peer record and writes it into the policy file. `SetKeptOff` does both under the record lock, as `SetServing` does.
- `lym peer keep-off <row>|all [--remove]` checks the row against the shipped language table.
  It refuses inside a tent or under a strand, in both forms, as `approve` does.
  The shell guard's peer-grant row now also denies it.
- The pairing (`farmwire.Pairing.Row`) names the hub's `gate.scoper` row.
  `farmcore.Admit` refuses a lease when the serving machine keeps that row off.
  While the serving machine keeps any row off, it also refuses a pairing that names no row, as one from an earlier build does.
- When the serving machine keeps the row off, `farmserve` answers the Provision with that refusal as the down cause and provisions nothing.
  The queue report carries the same refusal, so the sender's listener records when it started.
- On the sender, a hub whose row this machine keeps off weighs its peers alone, with no local fallback.
  The run waits for a connected peer, or for one the listener expects within its first-dial or redial grace.
  A refusal no older than `RedialGrace` holds the run, so a short `serve off` fails nothing.
  With no peer left, the run halts with each peer's cause and the way forward: the step on that peer, connecting a listed peer, or `lym peer keep-off --remove <entry>` here.
- A `--host farm` call (or `beam.gate_host: farm`) also has no local fallback now, and fails the same way without the keep-off part.
- `lym peer list` shows `kept_off`.
  It also lists under `keep_off_does_not_move` each live hub of a kept-off row whose farm is off or which names no peer.
  The same list holds each beam of such a hub whose `beam.gate_host` is local.

## Design decisions

- Keep-off never lifts a bar.
  A tier that `RunBar` keeps here still runs here, because `RunBar` reads no keep-off.
  That includes a counter limit, a memory cap, `gate.tiers.<t>.farm: false`, `beam.gate_host: local`, the farm switch off, or no peer.
  So the cases "a barred tier of a kept-off row runs here", "`beam.gate_host: local` wins" and "the switch off runs here" rest on `RunBar`'s existing rows and are not repeated in the new tables.
- A run whose worktree toolchain or dependencies cannot be sent to any farm also runs here when its row is kept off, rather than failing.
  The same goes for a run with a dependency list over the frame cap.
  Such a run cannot leave the machine, and failing it would block the hub for something keep-off cannot fix.
- An upkeep call with no `--host` keeps today's local fallback.
  Only a call that asks for the farm itself, through `--host farm` or `beam.gate_host: farm`, loses it.
- The throttle of the hub's farm machine applies to the hub's first peer alone.
  Starting a farm server and pairing still reach the chosen (first) peer.

## Tests

- `farmcore`: `TestDecideRoute` pins these cases:
  - next peer after a failure
  - no local fallback for a kept-off row
  - waiting for an expected peer and through a brief refusal
  - failure past `RedialGrace`
  - the same failure for a farm host
  - a local-candidate run not waiting out a refusal
- `farmcore`: `TestPickMachine` pins peer order on a tie, the margin, a peer against this machine, and farm-first.
- `farmcore`: `TestAdmit` gains rows for a kept-off row, `all`, an unnamed row and a row not kept off.
- `gateslot`: `TestChooseMachine` gains rows for two peers (one past the margin, one inside it) and a barred machine.
- `gatecli`: `TestPlaceTier_AcrossPeers` covers three cases: the next peer after a failed request, a kept-off row running on a peer though this machine is free, and a kept-off run halting with its way forward.
  `TestAwaitPeers` replaces the single-farm await test.
- `farmserve`, `peerengine`, `peercli` and `shellguard` gain rows in their existing tests for the refusals, the policy round trip, the verb's refusals, the list fields and the guard forms.

## Merge danger

**Door:** one-way
**Blast radius:** farm
