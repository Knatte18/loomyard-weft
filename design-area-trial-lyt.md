# Trial agents under tenter on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

Depends on: [`tented-tmpdir-per-session`](design-tented-tmpdir-per-session.md), [`strand-broker-daemon`](design-strand-broker-daemon.md), [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md), [`tenter-policy-drift-check`](design-tenter-policy-drift-check.md), [`creel-sender-spoof-check`](design-creel-sender-spoof-check.md), [`farm-listener-tent-test`](design-farm-listener-tent-test.md)

## Why

While the layered switch `shuttle.tenting` is on, lym starts each LLM session it spawns, the orch's included, through tenter,
which runs as the lym binary's own `lym tenter` verb (63ab82d29),
and runs the worktree code its own programs start inside it, such as gate tier commands (c8d19684a, 54b780b01); the dobby and creel's daemon run outside it.
A fault the tests miss could stop every agent of a hub, so the setup is tried on the sandbox hub `lyt` before any real hub turns `shuttle.tenting` on (operator, 2026-12-06).

## Plan

The ly orch drives the trial on `lyt` step by step, from a shell outside tenter, and stops at the first red step.

1. Way out first: with `shuttle.tenting` off, `lyt`'s agents start as today; turn it on, start an agent, turn it off again,
   and see the next agent start unconfined. No step below runs until this one is green.
2. Start: an agent of `lyt` runs under `lym tenter`, with its worktree as its area; the dobby and creel's daemon run outside it.
3. Two runs: a small darn task that lands, and one whose gate uses the farm and a gate test.
   Tools, git, network and the Claude login work inside each agent, and the local gate tiers run under the same `_tenter/` policy.
4. Closed means closed: an agent cannot read or write outside its grants, such as another hub's folder or `~/.ssh`.
5. Daily use: pause and resume, a restart of the hub, and a landing with its deploy.
6. Creel: an agent inside tenter posts and replies to `lyt`'s orch, itself tented.
   Its post to ly's orch, which runs unconfined, is refused, and `CREEL` posts the refusal back naming the relaunch under tenter (8a0302f11).
7. Cost: compare one task's run time on `lyt` with `shuttle.tenting` on and off.

## Outcome

Each fault found becomes a task of its own in P7.
Once every step is green, the README says agents under tenter are supported.
