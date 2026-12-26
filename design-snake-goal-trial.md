# Run the first goal project, the game Snake, in lyt on a dev build

`snake-goal-trial` · Task · research, workspaces, dobby · starting · Worktree-Create

## Operator decision (2026-12-26)

Trial approved: the first real goal project, the game Snake, runs in the sandbox hub `lyt` on a dev build of lym, before the parts are deployed.

## Question

Does a project go from the operator's interview to a reached goal by itself on today's `main`, and where does a person have to step in?

## What to run

One goal project in `lyt`, one interview, no repeats, on the default recipe and models.
The budget is the one the operator approves in the interview;
as a proposal the interviewer may put to them: 6 hours, 20 run starts and 4 evaluations.

1. Build the dev lym with `./deploy-dev` in this task's worktree, and use that `.dev-bin/lym`, by its absolute path, for every command against `lyt`.
   Build it once and leave it unchanged for the whole trial, unless the orch agrees to a new build after a fix.
2. Read the state of `lyt` first: `/home/knatte/Code/lym-test-LYMHUB/lym-test` is its prime.
   Its task `glyph-closed-probe` stands halted since 2026-12-15 and must not go on by itself when the dobby starts:
   hold it before the start. Leave the other old entries as they are.
3. Bring up the dobby and orch of `lyt` with the dev lym, and show that they, the sessions they start and the hooks of those sessions run the dev lym.
   A session that finds the installed `lym` instead makes the trial worthless: stop there and tell the orch.
4. Make the project `snake` on the board of `lyt`, with a short body: a Snake game to play on the operator's Linux desktop,
   and that everything else is asked in the interview. State there no language, look or rule of the game that the operator has not given.
5. Make and release its interview: a `motif` task with `motif.discussion.interactive` and `motif.discussion.goal_interview` on.
   The interview is held by the agent in `lyt`, with the operator in that agent's pane.
   Once that pane waits for the operator, send the orch the exact attach command, as `cd <worktree> && lym reed attach` with the lym to use.
   Never answer for the operator, and never type into that pane.
6. After the operator has approved the goal there, the project starts with `lym beam start-goal snake`. Then leave it alone.
7. Follow it until the goal is reached, a limit stops it or it stands still. When it stands still, record the state before anyone repairs it.

`lyt` has one gate tier, for Go under `services/api`. When the approved goal puts the game elsewhere or in another language,
record whether the project sets up its own gate; do it for the project only when it does not, and count that as a step a person had to take.

## Who runs it

The writer runs every command from its own pane, against the primes and worktrees of `lyt` only. Every rule and shell guard of the writer holds.
A lym verb refused to a run's session, such as one that makes a worktree in another hub, is asked of the orch, which runs it from the prime of `lyt`.
While the trial waits, for the operator or for the project, the writer asks the orch to say when to go on, and does not poll.

## Never

- Touch a process, a config or a run of any other hub on this machine, or install the dev lym over the installed one.
- Touch Septim or its farm. Turn the farm off in the config of `lyt` for the trial, and restore the setting afterwards.
- Fix lym in this run. Each fault goes on this hub's board as a note in the project `goal-driven-projects`.

## Report

`docs/research/snake-goal-trial.md`: the lym commit, the approved goal, checks and budget, what each stage did and how long it took,
the runs and evaluations used, and how it ended.
List every time a person had to step in, with the exact text of the stop: each of those is a fault to fix, the worst first.
State the load during the trial. Say where the game lies and how the operator starts it, and leave the game in place.
