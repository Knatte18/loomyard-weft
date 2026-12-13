# Trial agents under tenter on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

Depends on: [`account-links-tent-guard`](design-account-links-tent-guard.md)

## Why

While the layered switch `shuttle.tenting` is on, lym starts each LLM session it spawns, the orch's included, through tenter,
which runs as the lym binary's own `lym tenter` verb,
and runs the worktree code its own programs start inside it, such as gate tier commands; the dobby and creel's daemon run outside it.
A fault the tests miss could stop every agent of a hub, so the setup is tried on the sandbox hub `lyt` before any real hub turns `shuttle.tenting` on (operator, 2026-12-06).
Two known gaps stay open during the trial and are accepted on a sandbox hub (operator, 2026-12-13):
quarry's delta git runs outside `gitexec` (git-under-tent-f-followup-1aebb4),
and the editor autorun files are not yet read-only in the policy (autorun-files-read-only-policy).

## Plan

The ly orch drives the trial on `lyt` step by step, setting `lyt`'s config and filing and releasing its tasks from a shell outside tenter,
and stops at the first red step.
Runs on `lyt` do the work; the orch runs no test itself.

1. Way out first: with `shuttle.tenting` off, `lyt`'s agents start as today; turn it on, start an agent, turn it off again,
   and see the next agent start unconfined. No step below runs until this one is green.
2. Start: an agent of `lyt` runs under `lym tenter` with lym's agent policy; the dobby and creel's daemon run outside it.
3. Two runs: a small darn task that lands, and one whose gate uses the farm and a gate test.
   Tools, git, network and the Claude login work inside each agent, and the local gate tiers run under the same policy.
4. Closed means closed: an agent cannot read or write outside its grants, such as another hub's folder or `~/.ssh`.
5. Daily use: pause and resume, a restart of the hub, and a landing with its deploy.
6. Creel: an agent inside tenter posts and replies to `lyt`'s orch, itself tented.
   Its post to ly's orch, which runs unconfined, is refused, and `CREEL` posts the refusal back naming the relaunch under tenter.
7. Cost: compare one task's run time on `lyt` with `shuttle.tenting` on and off.
8. Hosts: list the hosts the tented agents reached, from the proxy's events file `~/.local/state/tenter/lym-agent-events.jsonl`,
   and mail the list to `ten:orch` for tenter's note untrusted-host-allowlist.

## Outcome

Each fault found becomes a task of its own.
Once every step is green, the README says agents under tenter are supported.
