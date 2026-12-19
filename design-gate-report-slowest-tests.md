# Name the slowest tests in lym gate report

`gate-report-slowest-tests` · Task · enhancement, gate · draft

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)

## Goal

`lym gate report` lists the slowest tests per tier, each with its package, elapsed seconds and the host it ran on,
read from the go-json output the gate's tier runs already record, newest whole-tree run per package.
A run cutting test time then starts from that list, as the fabricengine cut started from its slowest tests.

## Limits

- Read only what the tier runs record now; add no new measuring run.
- Fold the proof into an existing gate report test as rows; add no test function.
