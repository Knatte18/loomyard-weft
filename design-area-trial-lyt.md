# Trial the closed area on the sandbox hub lyt before any real hub

`area-trial-lyt` · Note · research, shed, creel, slack, farm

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
- 9a1d2a46c (`area-shell-bashrc`) fixed the denials the survey found:
  the area's outside access became a grant list, described in `docs/area-contract.md`.
  bash panes start from an rc file the area owns, so the denied `~/.bashrc` is gone;
  `/dev/tty`, `~/.ssh/config` and `~/.ssh/*.pub` are granted;
  and `lym area start` writes the machine id on the host before the area starts,
  which removes the blocker where no run could start on a machine with no machine id.
- Claude Code still has no state home of its own inside the area (left out of 9a1d2a46c).
- The survey also proposes reaching the darn run of step 3 with one `lym beam start` and stop from a host shell before the area is turned on.

## Since (board tidy, 2026-12-08)

- 662f724f2 removed lym's own Landlock and seccomp code, and 29eac013c (`lym-calls-tenter`) confines the area through tenter v0.1.0.
  An area start no longer refuses; `lym area start` checks the kernel through tenter.
  `TestArea` needs Landlock ABI 9 (Linux 7.1 or later), tmux and the user bus, and was not yet run on such a machine under tenter.
- The grant list moved out of the hub: the hub key `area.grants` in `area.yaml` is retired,
  and the list lives in `area-<hub key>.grants.yaml` beside the area file in the user's lym config directory,
  written only by `lym config area` from a host shell.
  Step 1 below sets any extra grant there.
- tenter v0.1.0 confines the filesystem only: no network or environment policy is written yet,
  so step 3's network and step 4's closed checks cover files alone until that lands.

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
