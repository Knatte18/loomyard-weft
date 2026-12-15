# Trial agents under tenter on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

## Why

While the layered switch `shuttle.tenting` is on, lym starts each LLM session it spawns in a task worktree through tenter,
which runs as the lym binary's own `lym tenter` verb,
and runs the worktree code its own programs start inside it, such as gate tier commands.
The orch and every other session in the prime run unconfined, as do the dobby and creel's daemon (operator, 2026-12-14).
A fault the tests miss could stop every agent of a hub, so the setup is tried on the sandbox hub `lyt` before any real hub turns `shuttle.tenting` on (operator, 2026-12-06).

## Plan

The ly orch drives the trial on `lyt` step by step, setting `lyt`'s config and filing and releasing its tasks from a shell outside tenter,
and stops at the first red step.
Runs on `lyt` do the work; the orch runs no test itself.
`lyt` reads its own `_tenter/grants.yaml`, which lym never writes,
so before step 2 it takes the shipped agent policy of 38da69d6a or later, keeping the hub's own additions,
and is approved with `lym tenter approve`.
That policy holds the `git_shim_dir` grant of the tented git shim and the `hub_dir` read grant on the whole hub directory,
and no write grant on the code store: a tented start that can still write it is refused.
Since 38da69d6a a tented launch or revival in the prime is refused (`PATTERN-tent-git-writes`), so `lyt`'s orch runs unconfined.
Since 8b174ba86 a tented merge step or Master's `webster reset` runs on the host under a second policy,
`internal/tenting/hostgitpolicy/grants.yaml`, and refuses until that file is copied into `lyt`'s directory under `tenter-git`
in lym's per-user state directory and approved with `lym tenter approve` under `TENTER_CONFIG_DIR` naming that directory.
Since 9f75b6735 a tented session's brokered `git add`, `git commit` and `git reset` run under that policy too, and refuse the same way.
That also comes before step 2.

1. Way out first: with `shuttle.tenting` off, `lyt`'s agents start as today; turn it on, start an agent, turn it off again,
   and see the next agent start unconfined. No step below runs until this one is green.
2. Start: an agent of `lyt` runs under `lym tenter` with lym's agent policy; the orch, the dobby and creel's daemon run outside it.
3. Two runs: a small darn task that lands, and one whose gate uses the farm and a gate test.
   Tools, git, network and the Claude login work inside each agent, and the local gate tiers run under the same policy.
   Since 3110d4d13 a tented session's Bolt board commits and records pulls go to the host through the broker:
   see a board write from inside a tent commit and push, and a records pull land,
   and see `runHostRecordsPull` refuse a diverged Bolt and one with no upstream.
4. Closed means closed: an agent cannot read or write outside its grants, such as another hub's folder or `~/.ssh`.
5. Daily use: pause and resume, a restart of the hub, and a landing with its deploy.
6. Creel: an agent inside tenter posts and replies to `lyt`'s own orch, which runs unconfined in the prime,
   and its post to ly's orch, on another hub, is refused, with `CREEL` posting the refusal back.
   lym carries the post and the reply since 5873bc568; an inject into the orch stays refused.
7. Cost: compare one task's run time on `lyt` with `shuttle.tenting` on and off.
8. Hosts: list the hosts the tented agents reached, from the proxy's events file `~/.local/state/tenter/lym-agent-events.jsonl`,
   and mail the list to `ten:orch` for tenter's note untrusted-host-allowlist.

## Outcome

Each fault found becomes a task of its own.
Once every step is green, the README says agents under tenter are supported.
