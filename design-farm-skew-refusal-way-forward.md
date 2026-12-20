# Farm build skew refuses a gate run after the slot wait, and its way forward omits --host local

`farm-skew-refusal-way-forward` · Task · bug, farm, gate

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md), [`farm-vet-truncated-cgo-file`](design-farm-vet-truncated-cgo-file.md)

Imported from [issue #523](https://github.com/Knatte18/loomyard/issues/523).

## What happened

`lym gate test` waited for a farm slot, then refused the call because the farm peer ran a different `lym` build than the hub.
Two runs met this.

One note (the peer's host name is replaced by `<peer>`):

> `lym gate test` waited for a farm slot, then refused the call because the farm on <peer> runs a different `lym` build than this hub.
> The refusal says the hub's gate runs stay on this machine, yet the same call kept refusing until `--host local` was added.
> Its way forward names peer steps and not that flag.

The other (same replacement):

> The first full gate call ended in exit 1 after two long slot waits, although tier0 and tier1 had passed:
> the farm peer <peer> ran another lym build than the hub (d99d7cde19f6 against 14df23bf77a0), and the refusal asked for steps only the operator can take.
> The same command passed on the next call with no change to the machine.

## Why it is abnormal

- The skew is reported only after the slot wait, and after other tiers have already run.
- The refusal says gate runs stay on this machine, but the next identical call refuses again.
- The way forward names only operator-only peer steps and omits `--host local`, which an agent can use.
- The same call passed once with no change to the machine, so the refusal is not stable between calls.

## What to do

- Check the peer's build before queuing for a farm slot, so a skew is reported before any slot wait or tier runs.
- Never fall back to `--host local` and never name it in the way forward: gate runs stay on the farm (operator rule).
  On a skew, the call waits for the release to reach the peer and then runs there, or names that wait as its way forward.
- Make the refusal text match what the next call does.

Provenance: test-fold-hubreconcile/burler-code-r1.md, test-cut-dobby-batten/weaver-14-batten-tier0-rig-wiring-a1.md
