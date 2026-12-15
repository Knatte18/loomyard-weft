# Pair a farm once per machine, not once per hub

A hub on a machine that is already paired with a farm machine now pairs itself, with no operator step.
The ssh key a hub offers the farm is the machine's, the same for every hub, yet the pairing record kept a key and packages per hub path.
So a hub on a paired machine counted as unpaired until it ran `lym gate farm pair` itself.

## What changes

- The farm machine's record (`machine.json` under the per-user state directory) now holds the farm machine's SSH destination (`SSH`) and this machine's public key (`Key`), beside each hub's own packages.
  A pairing replaces `Key` and clears the old per-hub `Keys` map.
  A record written before this change still holds `Keys`; the setup script keeps authorizing those keys until a pairing rewrites the record.
- `lym gate farm pair` with no `--ssh` and an empty `gate.farm.ssh` takes the destination of the one farm machine whose record keeps an `SSH` destination and lists a paired hub whose path still exists.
  It refuses, naming the way forward, when no record or more than one qualifies.
  An unreadable record is skipped, and the refusal names it only when no other record names a destination.
- A gate call in a hub's own worktree with `gate.farm.enabled` true and `gate.farm.listen` empty starts that pairing detached.
  It starts one at most once per `farmcore.JoinRetry` (10 minutes), under a join stamp (`join.at`) and a join lock (`join.lock`) in the hub's farm directory, so concurrent calls start one.
  Its output goes to `join.log` beside `start.log`.
  A call inside a tent starts none and logs a warning, since the listener the pairing starts would end with the tent's session.
- The setup script authorizes this machine's one key and installs the union of every paired hub's packages.
  A hub adds only the packages its gate needs, so a farm machine that lacks one of them is the one case that runs the script again.
- Pairing a hub with another farm machine still drops it from the first machine's record, but it no longer drops a key, since the key is the machine's.
  The first farm machine keeps this machine's key authorized.
- `farmthrottle.go` reads a hub's membership and bar refreshes from `Packages` instead of `Keys`, since `Keys` no longer lists every hub.
- `startFarmInBackground` and the new pairing share `startDetachedFarmVerb` and `touchStamp` in `farmssh.go`.
- `docs/gate-farm.md`, the `pair` help text and the package docs describe the per-machine pairing.

Closes nothing on the issue tracker.

## Design decisions

- The pairing record gains `SSH` and `Key` rather than a new file, so one lock and one script render cover them.
- A record with no `SSH`, written before this change, names no destination.
  The first `lym gate farm pair --ssh` from any hub writes it, and the other hubs join from then on.
- `MayJoinFarm` and `JoinDue` in `internal/farmcore/listener.go` hold the decision, so the gate call's side stays a thin caller.

## To check by hand

- The setup script authorizes `Key` plus every old per-hub key in `Keys` until a pairing rewrites the record.
  Check `machineSetupKeys` and `writeFarmMachineSetup` in `internal/gatecli/farmmachine.go` for whether that leftover authorization is acceptable.
- A background pairing's lacking-package notice stays in `.lym/farm/join.log` and reaches the operator in no other place.
  `docs/gate-farm.md` and `farmdoc.go` name that log as the detached pairing's output.
  Surfacing the notice is left for later work.
- `docs/gate-farm.md` changes in two places only.
  Read the rest of it for a remaining claim that pairing is per hub.
- Not run by hand: a real second hub joining a paired farm machine over SSH.
  No test in the diff has a second hub join a paired farm machine, and none covers `joinFarmInBackground` or its tent refusal.
  The unit tests in `internal/gatecli/farm_test.go` and `internal/farmcore/listener_test.go` cover the record, the destination lookup and `JoinDue`.
  The Linux integration tests only adjust the refusal text of a pair with no destination and date a join stamp ahead so no test's gate call starts a pairing.

## Merge danger

The door is one-way because `machine.json` gains `ssh` and `key` and no longer always holds `keys`,
and a binary that reads the record as before does not see the machine's key after a revert.
The blast radius is `gatecli`, where the pairing, the record and the detached join live;
the `farmcore` decision functions, the `lymdirs` file names and the doc follow it.

**Door:** one-way
**Blast radius:** gatecli
