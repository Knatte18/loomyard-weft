## Goal

```markdown
## Why

While the layered switch `shuttle.tenting` is on, lym starts each LLM session it spawns in a task worktree through tenter,
which runs as the lym binary's own `lym tenter` verb,
and runs the worktree code its own programs start inside it, such as gate tier commands.
The orch and every other session in the prime run unconfined, as do the dobby and creel's daemon (operator, 2026-12-14).
A fault the tests miss could stop every agent of a hub, so the setup is tried on the sandbox hub `lyt` before any real hub turns `shuttle.tenting` on (operator, 2026-12-06).

## Plan

This run's writer drives the trial on `lyt` step by step from its own pane, which runs outside tenter,
and stops at the first red step.
It sets `lyt`'s config with `env -C /home/knatte/Code/lym-test-LYMHUB/lym-test lym config shuttle --set tenting=<true|false>`,
and files and releases `lyt`'s tasks with `lym board` verbs run the same way, profile `speed`, one task at a time.
It reads each `lyt` run's state with `lym board get` and the run's `_lym/shed/<slug>/status.json`,
and sees whether an agent runs under tenter from its process chain (`ps`) and its environment.
Runs on `lyt` do the work; the writer runs no test itself, and lyt's agents run every gate.
A step only the operator can take, such as `lym tenter approve`, goes to the parent orch by creel, and the writer waits for it.
Cap: at most six `lyt` tasks in all; each step tried once, and once more after a fix lands.
The writer commits its report as `docs/research/area-trial-lyt.md`: each step, what it ran, what it saw, green or red.

State when the run starts (2026-12-15):
`lyt`'s agent policy and host git policy match the shipped ones byte for byte.
`lyt` task `glyph-demo-greet` started with `shuttle.tenting` off and its agent ran unconfined (step 1, first half, green).
`shuttle.tenting` was then set on and `lyt` task `glyph-rename-format` released, for the tented start.
`lyt`'s PR #2 on `Knatte18/lym-test` (branch `dummy-r2-greet`) is a fixture of lym's own tests: never close it or delete its branch.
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class design, severity BLOCKING, open in rounds 1)
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - idle-probe-wrong-cause (class design, severity MEDIUM, open in rounds 1)
  - steps-4-to-7-not-run-no-ruling (class decision, severity MEDIUM, open in rounds 1)
  - tented-start-faults-omitted (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-657658 -->
- Ruled by arbiter on 2026-12-15, on finding F5, at round 1 at Code-Bouncer of run area-trial-lyt: Steps 4 to 7 stay not run. The board entry's rule stops the trial at the first red step, step 3 is red, and the six-task cap is used up, so the trial ends at step 3 and a second trial covers steps 4 to 7.
  Follow-up work outside the run, filed as the board note area-trial-lyt-followup-657658 (Second tenter trial on lyt for steps 4 to 7).
<!-- /lym:ruling arbiter-r1-657658 -->

<!-- lym:ruling parent-1b91a0 -->
- Ruled by parent on 2026-12-15, on finding F5: Accept the trial as ended at step 3: step 3 is red (tenter refused the tented gate call, F2), and the plan's stop rule ends the trial at the first red step. Steps 4 to 7 stay recorded as not run, with that reason; the orch files a second trial for them once the gate refusal is fixed. Why: running more steps over a red step 3 tests nothing the refusal does not already block.
<!-- /lym:ruling parent-1b91a0 -->
