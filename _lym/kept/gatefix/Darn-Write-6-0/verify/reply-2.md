# Gate fixer reply

Nothing fixed: the report lists no code, test or lint failure, and I changed and committed no file.

## Left: the gate cannot place `tier0` on a farm

My one re-run of `lym gate test --gate darn-write` fails with the report's error:

> gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener

- `lym gate status` shows the listener live and no farm connected.
- The re-run logs that a start of the farm's server over SSH began and that no farm has dialled since.
- `tier5` has an empty scope and runs nothing.
- `tier1` ran no test: it carries an earlier pass of this tree, run log `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T104805Z-tier1-2860042.log`.
- The same output says `tier0` is covered by `tier1` and not run separately, yet the call fails on placing `tier0`.
  I did not investigate whether that is a fault in the gate.

This needs the farm machine connected, or the cause in its start log fixed (`lym farm --probe` on the farm lists the causes), then the gate run again.
I did not act on the farm or the peer.
