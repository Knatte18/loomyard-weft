# Reading a long gate target list still costs the second symptom of issue #394

`gate-target-list-read-cost` · Task · enhancement, gate · draft

Depends on: [`budget-finding-farm-draining`](design-budget-finding-farm-draining.md), [`python-support`](design-python-support.md)

## Seen (board tidy 20261205T111428Z)

`card-gate-tier0-only` (`baec05fb5`) closed issue #394, but the issue's second symptom, the cost of reading a long target list, is not addressed.

## Idea

Cut what an agent reads when a gate run names a long list of targets, such as a summary line per package instead of every target.