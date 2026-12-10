# Replace heddle per-machine operator layer with one shared layer for every hub

`heddle-shared-operator-layer` · Note · enhancement, heddle

## What was seen

Heddle's operator layer is `heddle.json` in the per-user lym config directory: it reaches every hub, but on one machine only,
and the heddle files Bolt renders, the `HEDDLE.md` index and the per-target files beside it, leave it out.
The operator wants no rules kept per machine, so the loomyard hub's repository layer now holds rules for every hub,
such as how the orch talks to the operator and settles stops,
beside rules for this repository alone, such as `update-plugins.sh` and pushing `main`.

## Idea (operator, 2026-12-10)

Two kinds of rules, kept apart:

- Rules for every repository run through LoomYard, on every machine: one shared layer every hub reads.
- Rules for one repository: the hub's repository layer in its Bolt, as now.

The shared layer replaces the per-machine operator layer, which goes.
It lives in a git repository of the operator's, synced by lym as Bolt is, and every hub's rendered files in Bolt show its entries with their layer.
Once it stands, the loomyard hub's `orch-rules` entry is split: the rules for every hub move to the shared layer,
and only `update-plugins.sh` and pushing `main` stay in the repository layer.
