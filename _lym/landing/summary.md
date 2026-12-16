# Place gate runs on every connected peer, and keep a language row off

A tier run now goes to whichever of this machine and the hub's connected peers is expected to finish it first.
Before, only the chosen peer took runs.
A machine can also keep a language row's gates off itself, for its own hubs and its peers' alike,
so a machine that is slow at one language hands that work to others.

## Placement

- `auto` weighs this machine against every connected peer.
  A tie between peers inside the move margin goes by `gate.farm.peers` order.
- `farm-first` sends a run of tier1 or above to the first peer in that order with free slots, and weighs tier0 as `auto` does.
- `farm` waits on peers alone.
  It now fails, naming each peer's cause and a way forward, when no listed peer that can take the run is connected or expected.
  Before, a run with no farm to go to ran here.
- A peer whose lease request fails is skipped for the next connected peer before the run falls to this machine.
- A run that may run here no longer waits for a peer that is expected to dial.
- For a hub with no kept-off row, an upkeep call with no `--host` still runs here while no peer is up.

## Keep-off

`lym peer keep-off <row>|all` records the row in the peer record and the policy file, and `--remove` lifts it.
Like `approve`, it refuses inside a tent and under a strand, and the shell guard denies it to agents.
`lym peer list` shows the kept-off rows, and each hub and beam whose runs keep-off does not move off this machine.

- A hub of a kept-off row has no fallback here.
  Its runs wait for a peer, and a refusal older than `farmlisten.RedialGrace` counts as that peer being unable to take them.
  A run that no listed peer, connected or expected, can take fails.
  The failure names each peer's cause, the step on that peer or connecting a listed one, and `lym peer keep-off --remove` here.
- For such a hub, once a peer grants a lease, a rerun also goes to a peer,
  and a budget re-run the farm cannot run leaves the budget unconfirmed.
- Such work still runs here when it cannot leave the machine: a tier a bar keeps here,
  a run whose toolchain or dependencies cannot be sent or whose request is over the frame cap,
  and tests a passing farm run skipped for something the farm lacks.
- `beam.gate_host: local` and a hub with the farm off or no peer run here too.

## The serving side

The pairing now names the hub's `gate.scoper` row.
A server refuses the leases and the Provision of a kept-off row, and, while any row is kept off, of a pairing that names none.
So a server that keeps a row off refuses a peer paired by an earlier build until it is paired again.
`lym gate farm pair` now also hands the pairing to the hub's other live farm-user peers.
It does so only when the chosen peer is a farm-user machine that answers the login and is the one `--ssh`, if given, names.

## To check by hand

No test covers that hand-off to further peers, since it needs an SSH login: run `lym gate farm pair` with two farm-user peers.

The throttle now follows the peer a run is on.
A farm machine record that holds no SSH destination is matched by the destination as written,
so it matches nothing when `ssh` resolves that host to another name (`internal/gatecli/farmthrottle.go`, `reachedAt`).

Each of the following was a fault in this branch's own new or changed behaviour, not a defect on `main`.
The code addresses each; confirm it:

- An `auto` run waits for a down peer that is redialing: `internal/farmcore/route.go`, `DecideRoute`.
- A draining listener fails a kept-off or `farm` run at once: `internal/gatecli/farmchoice.go`, `decideRoute`.
- One failed request rules a peer out for the whole run: `internal/gatecli/farmchoice.go`, `placeTier`.
- The throttle follows the hub and not the peer: `internal/gatecli/farmroute.go`, `placeRun`.
- A peer with no run history weighs as a run time of zero: `internal/gateslot/chooser.go`, `ChooseMachine`.
- Further farm-user peers never get the row: `internal/gatecli/farmssh.go` and `pair.go`.
- `lym peer list` names the wrong hubs and beams: `internal/peercli/list.go`, `keptOffStays`.
- The farm document describes the old placement: `docs/gate-farm.md`.
- The `farm` setting's comments promise a fallback here:
  `internal/dobbyengine/template.yaml` and `internal/beamsetting/beamsetting.go`.
- Help text and package docs contradict the new placement: `internal/gatecli`, `farm.go`, `farmdoc.go`, `run.go` and `doc.go`.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The peer record, the policy file and the pairing gain fields that other binaries read.
An earlier build ignores them, so after a revert a kept-off row runs on the machine again.
