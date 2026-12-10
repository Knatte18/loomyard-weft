# Trial agents under tenter on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

Depends on: [`tenter-wraps-each-agent`](design-tenter-wraps-each-agent.md), [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md), [`area-network-policy`](design-area-network-policy.md)

## Why

lym starts each agent session it spawns through the standalone `tenter` binary when one is on PATH; lym itself, the orch, the dobby and the gates run outside it.
A fault the tests miss could stop every agent of a hub, so the setup is tried on the sandbox hub `lyt` before any real hub has `tenter` on PATH (operator, 2026-12-06).

## Plan

The ly orch drives the trial on `lyt` step by step, from a shell outside tenter, and stops at the first red step.

1. Way out first: with `tenter` off PATH, `lyt`'s agents start as today; put it on PATH, start an agent, take it off again,
   and see the next agent start unconfined. No step below runs until this one is green.
2. Start: an agent of `lyt` runs under `tenter`, with its worktree as its area; the orch, the dobby and creel run outside it.
3. Two runs: a small darn task that lands, and one whose gate uses the farm and a gate test.
   Tools, git, network and the Claude login work inside each agent.
4. Closed means closed: an agent cannot read or write outside its grants, such as another hub's folder or `~/.ssh`.
5. Daily use: pause and resume, a restart of the hub, and a landing with its deploy.
6. Creel: an agent inside tenter posts and replies to ly's orch.
7. Cost: compare one task's run time on `lyt` with and without `tenter` on PATH.

## Outcome

Each fault found becomes a task of its own in P7.
Once every step is green, the README says agents under tenter are supported.
