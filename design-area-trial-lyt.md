# Trial the closed area on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

Depends on: [`area-shell-bashrc`](design-area-shell-bashrc.md)

## Seen (orch, 2026-12-06)

- Every task of P7 has landed, and `TestArea` boots an area with a real Landlock domain on Neve (ABI 11).
- No real hub has run in a closed area yet: `area.enabled` is off by default, no hub has an area file,
  and the README still says the closed area is not supported.
- A fault the tests miss could lock a hub's every session, so the area is tried on the sandbox hub `lyt` before any real hub turns it on (operator, 2026-12-06).

## Since (board tidy, 2026-12-07)

- The trial stopped at its first step, with a denied `~/.bashrc` and a failing `lym claude login`.
- The failing `lym claude login` is fixed in 10fa3286f: Claude started in print mode because the verb handed it the summary writer's pipe, not the terminal.
  The closed area was not its cause.
- The survey `area-outside-needs-survey` landed in cf2d150fd.
  Its report, `docs/research/area-outside-needs-survey.md`, lists every denial and outside need of a hub's life in the area.
  Its design questions wait in the parked note `area-design-round`, and the trial resumes once their fixes land.
- The report names a blocker the plan below does not:
  on a machine with no machine id, lym inside the area cannot write `~/.config/lym/machine.lock`, so no run starts.
  It also proposes reaching the darn run of step 3 with one `lym beam start` and stop from a host shell before the area is turned on.

## Plan

The ly orch drives the trial on `lyt` step by step, from a shell outside every area, and stops at the first red step.

1. Way out first: `lym area init` and `area.enabled=true` on `lyt`, start the hub, stop it with `lym area stop` from a host shell,
   turn `area.enabled` off and on again, and see the hub start as a hub with no area. No step below runs until this one is green.
2. Boot: `lym area show` lists the expected contract; the hub's orch, dobby and creel come up inside the area.
3. Two runs inside the area: a small darn task that lands, and one whose gate uses the farm and a gate test.
   Tools, git, network and the Claude login work.
4. Closed means closed: a session cannot read or write outside its grants, such as another hub's folder or `~/.ssh`.
5. Daily use: pause and resume, a restart of the hub, and a landing with its deploy.
6. Slack relay: start it from `lyt` in the area, send a line each way, restart the hub, and see the relay come back.
7. Creel across hubs: post and reply between ly and `lyt` with `lyt` alone in an area,
   then between two hubs that each run an area, such as `lyt` and `sbone`.
8. Cost: compare one package's gate time on `lyt` with and without the area.

## Outcome

Each fault found becomes a task of its own in P7.
Once every step is green, the README's closed-area section says the area is supported, and P7 closes.
