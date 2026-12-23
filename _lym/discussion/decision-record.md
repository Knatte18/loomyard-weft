## Goal

```markdown
## Goal

Audit the landed runs below from their records and transcripts,
and propose changes to lym's agent environment, most severe first.
Write one report and its line in the research index, and change nothing else: no production code, no test, no stencil and nothing under Bolt.
File nothing on the board and no issue; the operator picks which proposals become board notes.

## The runs

The runs landed after 2026-12-21T00:00:00Z and up to 2026-12-23T15:31:09Z:

- `model-bench-5-6`, landed 2026-12-22T14:11:25Z
- `decision-rule-at-describe`, landed 2026-12-22T15:09:51Z
- `session-prices-and-spans`, landed 2026-12-22T15:17:43Z
- `board-skill-without-policy`, landed 2026-12-22T15:47:50Z
- `tent-out-2-machine`, landed 2026-12-22T16:42:06Z
- `tent-out-3-code-runs`, landed 2026-12-22T16:50:04Z
- `tent-out-1-exits`, landed 2026-12-22T17:28:57Z
- `tent-out-4-sessions`, landed 2026-12-22T19:19:08Z
- `lym-long-lived-heap-cut`, landed 2026-12-23T06:44:13Z
- `tent-out-5-rest`, landed 2026-12-23T07:24:53Z
- `weaver-takes-added-cards`, landed 2026-12-23T14:34:40Z
- `dobby-pass-wave-c21aa2-decisions`, landed 2026-12-23T14:42:01Z
- `launcher-full-names`, landed 2026-12-23T15:05:14Z
- `scribe-skill-switch`, landed 2026-12-23T15:08:23Z
- `farm-window-says-nothing`, landed 2026-12-23T15:15:19Z
- `session-windows-and-env`, landed 2026-12-23T15:20:07Z
- `merge-in-landing-old-commit`, landed 2026-12-23T15:27:38Z

## 1. The figures

Run each of these once from the repository root, before you read anything else:

- `tools/retro/retro.sh docs/research/retro/retro-20261223-153109 model-bench-5-6 decision-rule-at-describe session-prices-and-spans board-skill-without-policy tent-out-2-machine tent-out-3-code-runs tent-out-1-exits tent-out-4-sessions lym-long-lived-heap-cut tent-out-5-rest weaver-takes-added-cards dobby-pass-wave-c21aa2-decisions launcher-full-names scribe-skill-switch farm-window-says-nothing session-windows-and-env merge-in-landing-old-commit`
  writes `figures.md` and the tables behind it into the report directory.
  Its header names each table and column.
- `tools/tokencount/tokencount.sh -out docs/research/retro/retro-20261223-153109/tokencount.md model-bench-5-6 decision-rule-at-describe session-prices-and-spans board-skill-without-policy tent-out-2-machine tent-out-3-code-runs tent-out-1-exits tent-out-4-sessions lym-long-lived-heap-cut tent-out-5-rest weaver-takes-added-cards dobby-pass-wave-c21aa2-decisions launcher-full-names scribe-skill-switch farm-window-says-nothing session-windows-and-env merge-in-landing-old-commit`
  writes each run's cost per segment and part.
- `tools/forkaudit/forkaudit.sh --runs model-bench-5-6,decision-rule-at-describe,session-prices-and-spans,board-skill-without-policy,tent-out-2-machine,tent-out-3-code-runs,tent-out-1-exits,tent-out-4-sessions,lym-long-lived-heap-cut,tent-out-5-rest,weaver-takes-added-cards,dobby-pass-wave-c21aa2-decisions,launcher-full-names,scribe-skill-switch,farm-window-says-nothing,session-windows-and-env,merge-in-landing-old-commit --out docs/research/retro/retro-20261223-153109/forkaudit.md --work .scratch/forkaudit`
  writes what the Webster implementer forks read; a run with no Webster fork matches none.

Keep every file they write beside the report, and remove `.scratch/forkaudit` after.
When a script fails, say so in the report with its error, and work from the figures the others gave.

## 2. The reading

Read what the figures point at, and nothing they do not.
Read at most 12 moments in all.
A moment is one span of at most 30 turns of one session's transcript,
or one stencil, heddle passage or section of `CLAUDE.local.md` that a span showed an agent acting on.
A session's transcript is `<session>.jsonl` under the run's directory in `~/.claude/projects`,
and a fork's lies under `<session>/subagents/`; read a span with `jq`, never the whole file.

Answer each question for the runs, with the moment that shows the answer:

- Which producer's turns or cost stand out against its median, and what in the session made it so?
- Which serial single lookups could have shared a turn, and which instruction failed to batch them?
- Which commands did a guard refuse, and what led the agent to try them?
- Which verify gate failures went to a fixer or back to the writer, and could a check have caught the fault earlier?
- Which review findings recur across runs or rounds, and of which kind?
- Which instruction had no effect: a sentence the sessions broke, or one they never needed?
- Where did an agent search for something it should have been told: a path, a command, a format?

## 3. The proposals

Route each proposal by the fault it fixes:

- A mechanical fault becomes a check: a shell guard row, a lint, a gate or a test.
- A judgement call becomes a reviewer rubric line.
- An instruction with no effect becomes a deletion.
- A new prompt sentence is the last resort: propose one only when no check, rubric line or deletion fits, and say why.

Each proposal names the file it changes, the route, and the moment it traces to:
the run's slug, the session's first eight characters and the turn.

## 4. The report

Write `docs/research/retro/retro-20261223-153109/report.md`, and keep the directory's name as it is:
the next `lym retro` reads its stamp from it.
The report holds:

- the runs and the window above;
- the figures that matter to a proposal, cut from `figures.md`, which stays beside the report whole;
- the proposals, most severe first, each with its severity, route, file and moment;
- the questions above that the runs gave no answer to, one line each.

Add one line for the report under a `retro` section of `docs/research/README.md`,
creating the section when it has none.
Every report under `docs/research/retro` is listed there.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
