# Add `lym peer slots` to change an approved peer's slot cap

Raising the slot cap of an approved peer took a whole new `lym peer approve`,
which shows a pairing code and asks for a yes at a terminal.
It refuses with no terminal, so it cannot run over an admin login that has none.

`lym peer slots <machine> <count>` changes the cap alone and keeps the peer's hubs, key and link.

- It shows the old and the new cap, the pool before and after and the machine's hardware threads,
  and asks for one yes at a terminal.
- `--yes` answers that question, so the operator's own login with no terminal can run it.
- It refuses inside a tent and under a lym strand, `--yes` or not.
- It refuses a count below 1 and a peer this machine has not approved.

`lym peer approve`'s no-terminal refusal now names `lym peer slots` when only the cap could be changing:
the peer is approved with no offer pending, no `--offer` token is given,
`--hubs` is left out or names the accepted hubs, and `--slots` is left out or differs from the cap held.
The note on a pool above the hardware threads now points at `lym peer slots` to lower a cap.

The new `peerengine.SetSlots` rewrites the record and the policy file in one step,
and returns the replaced cap as read under the record's lock.

The shell guard's peer-grant deny still matches only `approve`, `keep-off` and `serve on`,
so `lym peer slots` is refused by its own strand and tent checks alone.
The deny's message is reworded to name only what it refuses.

The docs for the gate farm, the overview and the peer-join pattern cover the new verb.

To check by hand: `lym peer slots <machine> <count> --yes` over a real admin login with no terminal was not run.

## Merge danger

**Door:** two-way
**Blast radius:** peer
