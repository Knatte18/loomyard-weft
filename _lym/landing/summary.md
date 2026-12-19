# Change an approved peer's slot cap with lym peer slots

Raising the slot cap of a peer that is already approved used to need a whole new `lym peer approve`.
That verb shows a pairing code and asks for a yes at a terminal, and refuses with no terminal,
so the cap could not be changed over the operator's admin login to the farm machine.

`lym peer slots <machine> <count>` now changes the cap of a peer this machine already approved and nothing else:
its hubs, pinned ports, key, mode and relay key line stay as they are.

- It shows the old and the new cap, the farm server's pool before and after, and the machine's hardware threads,
  and asks for the operator's yes at a terminal.
- `--yes` answers that question, so a login with no terminal can run it.
- Inside a tent or under a lym strand it refuses as `lym peer approve` does, `--yes` or not.
- It refuses a count that is no whole number of 1 or more, and a machine the record does not approve, naming `lym peer approve`.
- Its result carries `previous_slots`, `slots`, `pool_slots`, `threads`, and a `pool_note` when the pool passes the threads.

`lym peer approve`'s no-terminal refusal now names `lym peer slots <machine> <count>` when the peer is approved already,
no offer of it is pending, no `--offer` token is given, `--hubs` is absent or names the accepted hubs,
and `--slots` is absent or differs from the cap held.
The pool note both verbs print now names `lym peer slots` as the way to lower a cap.

In `lymnet/peerengine`, `SetSlots` sets the cap under the record's lock and rewrites the policy in the same step,
so a running farm server picks up the new pool at its next lease.

## Design decisions

- The slot change is a verb of its own, not an `approve` form: it changes no key and no hub, so it has no pairing code to show,
  and the `--yes` path cannot widen into an approval of a new peer or hub.
- The shell-guard row that refuses `lym peer approve`, `keep-off` and `serve on` in agent sessions does not list `slots`.
  The verb's own strand and tent refusals keep it from any agent session,
  and the guard's text match could refuse the intended remote run, where the command is passed to a login on the farm machine.
- The `pattern/PATTERN-peer-join.md` background gains a bullet: a cap change alone goes through `lym peer slots`, which takes `--yes` and still refuses a strand and a tent.

## Docs

`docs/gate-farm.md` documents the verb beside the peer verbs and in the farm's slot section, `docs/overview.md` lists it under `internal/peercli`,
and the package docs of `internal/peercli` and `lymnet/peerengine` describe it.

## To check by hand

Over the admin login to the farm machine, run `lym peer slots <peer> <count> --yes` and confirm that `lym peer list` shows the new cap
and that the farm server's queue report names the new pool.

## Merge danger

**Door:** two-way
**Blast radius:** peercli
