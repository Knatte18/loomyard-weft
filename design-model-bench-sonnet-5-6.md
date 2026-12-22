# Bench Sonnet 5.6 against Sonnet 5.5 on speed, quality and fan-out

`model-bench-sonnet-5-6` · Task · research, claude · starting · Worktree-Create

Anthropic released Claude Sonnet 5.6 (`claude-sonnet-5-6`) on 2026-12-21.
This bench compares it with `claude-sonnet-5-5` alone, on speed, quality and fan-out, and never ranks it against Opus.
A sibling run, `model-bench-5-6`, does the same for Opus 5.6 against 5.5.
The four models start at the same time from exactly the same starting point: a task Loomyard has already landed.

## Limits set by the operator

- No heavy gates: no `lym gate` call, no Go test, no verify and no fixer.
  A bench session may run `go build` and `go vet` on packages it names, never `./...`.
- Every bench session and judge runs on account B.
  The hub orch pins the pairs, since `lym claude account set` refuses a run's session.
- Six other runs are on hold. Do not resume, message or change them, and do not lift any pause.
- File no board note: put every follow-up in the report, since a new note could start another run.

## Starting point

`spawn-fits-window`, a darn run landed 2026-12-05, at its base commit `0312ee037`.
Its records at that commit give the task's own entry text.
Make two bench pairs with `lym fabric add`, `b1` for 5.5 and `b2` for 5.6, both at `medium`.
Name each model by its full id: `claude:claude-sonnet-5-5[medium]` and `claude:claude-sonnet-5-6[medium]`.
No pair's tree holds the landed change, later commits, `docs/research` or another pair's work.
Forbid reading them through git in the prompt, and check each transcript for it.

## Round 1: write

Each model does the Darn-Write work from the base, 2 sessions.
Run the writer's rendered prompt through `lym shuttle run --prompt-file`, identical but for paths and model.
Take the prompt from the current `Darn-Write` stencil, with the limits above replacing its verify and gate steps.
Agree the prompt with the sibling run by mail before either is ready, so all four sessions get the same text:
the sibling writes it, and this run takes it unchanged.

## Round 2: review with fan

Set both pairs to the same code: the base with
`docs/research/sonnet-fan-bench/code-spawn-fits-window/round-1.diff` applied.
Each runs the Code-Review row once with `lym loom step` and the `review-code` fan, 2 sessions, ending before any fixer.
The model under test is both the reviewer and its forks.
Follow the replay method of `docs/research/sonnet-fan-bench.md`.

## Start signal

Before each round, mail `ly:orch` that both pairs are ready, with their names, and wait.
The orch pins account B and tells this run and its sibling to start together.
Start both sessions of the round at once on that word.
Before each round read B's weekly use with `lym claude account show`: at 96% or more start no round, and report what is done.

## Judging

Two judges, `claude:claude-fable-5-2[medium]`, one per round, each reading its two outputs blind as A and B.
The write judge also reads the landed change as one valid solution, not as the answer key,
and names defects, missing parts and needless code.
The review judge checks each claimed defect against the code, rates its impact, marks false findings
and matches findings across the two reviews; it gets the known defects only after it has judged.

The cap is 6 sessions, forks not counted, plus one rerun of a session that failed on infrastructure.
Confirm each session's model from its transcript, forks included, and drop a session that ran another model.
Never wait for a quiet machine; state the load during each round.

## Measures

From the transcripts, forks included and messages deduplicated by id, read with `jq`:

- wall time from prompt to finish, time to the first tool call, and output tokens a second over the model's own time;
- calls, input, cache write, cache read and output tokens, and the largest context;
- dollars per million tokens, input / 1h cache write / cache read / output, at 2 / 4 / 0.10 / 10 for both models,
  computed from the tokens since lym's own price table has no 5.6 row;
- for the fan: lenses asked for, forks started, how many ran at once, whether the reviewer waited for all of them,
  forks the review never used, and any fork audit failure.

## Report

`docs/research/model-bench-sonnet-5-6.md`, its data in the folder of the same name, and a line in the research index.
It opens with the answers on speed, quality and fan-out, then says per role, darn writer, Code-Review reviewer,
implementer and fixer, whether lym takes 5.6 or keeps 5.5.
Mark what rests on a single sample.
Store both written changes as diffs, so their tests can run on the farm later, and say that they have not been tested.
Remove the bench pairs when the report is written.
