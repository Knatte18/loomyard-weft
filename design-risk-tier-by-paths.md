# Changed paths pick review depth and gate scope

`risk-tier-by-paths` · Task · enhancement, gate, burler, config · draft

Depends on: [`gate-reuse-same-tree`](design-gate-reuse-same-tree.md)

## Seen (2026-12-01)

The orchestrator survey of October 2026 (yylo) chooses review depth and gate scope from globs over the changed paths:
a change to sensitive paths gets the deeper review and the wider gate, a change elsewhere the lighter ones.
lym sets a run's review rounds from its board profile, chosen before the run, and its gate scope from the gate key alone.

## Idea

A hub config maps path globs to a risk level.
The paths a run changed pick its review profile and its gate scope before Finalize:
a change confined to low-risk paths takes the lighter review and the changed packages alone,
and one touching a high-risk path takes the deeper review and the packages that depend on it.
