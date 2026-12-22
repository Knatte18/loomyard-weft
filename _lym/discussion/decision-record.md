## Goal

```markdown
Anthropic released Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6 (`claude-sonnet-5-6`) on 2026-12-21.
The aliases `opus` and `sonnet` in `models.yaml` follow the newest model, so lym's roles move to 5.6 unless they are pinned.
This bench compares each with its 5.5 predecessor on speed, quality and fan-out,
and recommends per role whether lym takes 5.6, keeps 5.5 or changes effort.

## Limits set by the operator

- No heavy gates: the farm is down and Neve is a laptop on a trip.
  Neither the writer nor a bench session runs `lym gate test`, `go build`, `go vet` or a Go test.
- Every bench session and judge runs on account B.
  Pin each bench pair with `lym claude account set B` in it before its first session.
- Six other runs are on hold. Do not resume, message or change them, and do not lift any pause.
- File no board note: put every follow-up in the report, since a new note could start another run.

## Questions

1. Speed: how long does each model take from prompt to finish, and how many output tokens a second does it write?
2. Quality: which known defects does a review find, how many of its findings are false, and is written code correct?
3. Fan-out: does a reviewer with a lens fan start every fork, start them together, wait for all of them
   and carry their findings into the review? What does the fan find beyond a single reviewer, and at what cost?
4. Effort: does `low` on 5.6 match `medium` on 5.5?

## Models

Name each model by its full id in the model spec, never by alias:
`claude:claude-opus-5-5`, `claude:claude-opus-5-6`, `claude:claude-sonnet-5-5` and `claude:claude-sonnet-5-6`.
Confirm the model of every session from its transcript, forks included, and drop a session that ran another model.

## Runs

At most 26 sessions in all, forks not counted: 22 bench sessions and 4 judges, one repeat each.
A session that failed on infrastructure may be run again once, inside the same cap.

**Stage 1, 14 sessions**

- Code-Review of `code-spawn-fits-window`: the four models at `medium`,
  each once with an empty `reviewer_fan` and once with the `review-code` fan. 8 sessions.
- The coding task: the four models at `medium`, and both 5.6 models at `low`. 6 sessions.

**Stage 2, 8 sessions**

- Code-Review of `code-sensitive-path-commit-guard`, the same eight setups.
  Run it only when stage 1 leaves a recommendation open, and say in the report which one.

Run the 5.5 and the 5.6 session of one setup at the same time, and at most two bench sessions at once.
Never wait for a quiet machine; state the load during each pair.
Before each pair read B's weekly use with `lym claude account show`, and start no new session at 96% or more:
report on what is done, and name what is missing.

## Code-Review replays

Follow the replay method of `docs/research/sonnet-fan-bench.md`:
the real review row, driven once with `lym loom step` in its own bench pair made with `lym fabric add`,
on the code rebuilt from that study's `round-1.diff`, ending before any fixer runs.
Set the reviewer model and fan in the pair's local config layer.
The pair's tree must not hold `docs/research`, whose reports give the answers away.
Run the 5.5 models again rather than reuse the recorded rounds, which ran older stencils.
Remove the bench pairs when the report is written.

One judge per input and fan shape, `claude:claude-fable-5-2[medium]`, reads the four reviews blind under shuffled letters.
It checks every claimed defect against the code, rates its impact, marks false findings and matches findings across the reviews.
Give it the defects the earlier study knows only after it has judged.

## Coding task

One self-contained Python module, standard library only, in the manner of `docs/benchmarks/haiku-5-5.md` but harder:
every 5.5 model scored 66 of 66 there at `medium`, so that task separates nothing.
Write the task, a reference solution and a grader first, and check the grader against the reference.
The sessions get the same prompt, cannot see the grader, the reference or each other's output,
and run through `lym shuttle run --prompt-file` with their own output directory.
Running Python for the grader and the sessions' own small tests is allowed for this task; analysis of transcripts uses `jq`.
Keep the prompt, the grader, the reference and every output with the report.

## Measures

From the transcripts, forks included and messages deduplicated by id:

- wall time from prompt to finish, time to the first tool call, and output tokens a second over the model's own time;
- calls, input, cache write, cache read and output tokens, and the largest context;
- dollars at list price per million tokens, input / 1h cache write / cache read / output:
  Opus 5.5 and 5.6 at 4 / 8 / 0.20 / 20, Sonnet 5.5 and 5.6 at 2 / 4 / 0.10 / 10.
  Compute them from the tokens: lym's own price table has no 5.6 row and an older Sonnet 5.5 cache-read price;
- for a fan: lenses asked for, forks started, how many ran at once, forks the review never used,
  and any fork audit failure.

## Report

`docs/research/model-bench-5-6.md`, its data in `docs/research/model-bench-5-6/`, and a line in the research index.
It opens with the answer to each question and a table of recommendations for lym's roles:
darn writer, Code-Review reviewer, implementer, fixer and orch.
Mark a recommendation that rests on a single sample as such.
State that whole darn runs with their verify gates were not measured, and what such a trial should cover once the farm is up.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-22): This run benches Opus 5.6 against 5.5 only

Decision: This replaces everything in the entry's body but its Limits. The operator split the bench: this run compares only `claude-opus-5-6` with `claude-opus-5-5`. A new sibling run, `model-bench-sonnet-5-6`, does the same for Sonnet. All four models start at the same time from exactly the same starting point.  Follow the body of the sibling's board entry, `lym board get model-bench-sonnet-5-6 --body`, as this run's scope, with these differences: the models are `claude:claude-opus-5-5[medium]` in pair `model-bench-5-6-b1` and `claude:claude-opus-5-6[medium]` in `model-bench-5-6-b2`; the prices are 4 / 8 / 0.20 / 20; the report is `docs/research/model-bench-opus-5-6.md` with its data folder of the same name; the roles in its recommendations also include orch; and this run is the one that writes the shared round 1 prompt and mails its path to `ly:model-bench-sonnet-5-6:darn`.  There is no Python coding task, no `low` effort, no review without a fan, no second review input and no comparison of Sonnet with Opus. The cap is 6 sessions: 2 write, 2 review, 2 judges. Remove the unused pairs `-b3` to `-b9` with `lym fabric remove`. The hub orch pins account B on `-b1` and `-b2`. Before each round mail `ly:orch` that both pairs are ready, then wait for the start signal, which goes to both runs together.

Rationale: The operator split the bench per model family and wants all four models started together from one landed task; Sonnet and Opus are not compared.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
