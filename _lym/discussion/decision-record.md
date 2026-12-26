## Goal

```markdown
Decided by the operator on 2026-12-26.
The project's body holds the whole design this is a part of.

## When it starts

When no task runs or waits in the goal project and no note needed for the goal is open.
`[beam drained]` is the nearest signal today, but it ignores open notes, and its instructions tell the orch to prepare the landing.

## What runs

- An ordinary task with a brief lym ships, which nobody edits per round; no new agent role yet.
- It is independent of the orch and of those who built the result, and changes no source file.
- It runs each check and tries the built program for real.
  It answers each check passed, failed or not tried, with the command, reading or screenshot that shows it.
- The first evaluation makes one broad search with several agents at once.
  Each later one tests only the findings of that list and the checks again:
  a cold agent finds a few new things each time, and that would give many heavy rounds.

## What it files

- Notes in the project, never tasks. The autonomy module, its agents and the orch make tasks of them, as of any other note.
- Each note is marked as needed for the goal or as one that can wait.
  Only the first become tasks before the goal is reached.

## What code settles from the answers

- The goal is reached when every must has passed, and every should has passed or is accepted as good enough.
- A check that passed before and now fails comes first in the next round.
- Two evaluations in a row where no check went from failed to passed stop the work, as a spent budget does.
- A must that cannot be reached gives a knock-off that holds only that part.

## The end

The orch writes a final report for the operator: each check with its answer, each should accepted as good enough,
the notes that can wait, and the hours, runs and evaluations used.
The work then waits for the operator's approval.

## How the evaluator learns to start and try the program

Decided by the orch on 2026-12-26, on the operator's word to take the choice.

- The goal project's own repository holds a `verify` skill under `.claude/skills/`:
  how to build the program, start it, steer it, read what it shows and stop it.
- The first task that makes the program runnable writes it, and a task that changes how the program starts or is steered updates it.
- The evaluation's brief names the file, and the evaluator follows it.
  When the file is missing or wrong, the evaluator finds the way itself and files a note needed for the goal.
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
  - F9 (class decision, severity MEDIUM, open in rounds 1)
  - evaluation-filed-while-parked-task-runs (class design, severity MEDIUM, open in rounds 1)
  - evaluation-source-change-unguarded (class decision, severity MEDIUM, open in rounds 1)
  - every-machine-files-evaluation (class scope, severity MEDIUM, open in rounds 1)
  - no-final-report-prompt-at-limit (class design, severity MEDIUM, open in rounds 1)
  - not-tried-check-stalls-project (class design, severity MEDIUM, open in rounds 1)
  - run-between-filing-and-start-unevaluated (class design, severity MEDIUM, open in rounds 1)
  - unmarked-evaluator-note-accepted (class design, severity MEDIUM, open in rounds 1)
  - verify-skill-rule-misses-task-makers (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-0364af -->
- Ruled by arbiter on 2026-12-26, on finding F9, at round 1 at Code-Bouncer of run goal-evaluation: Accept the gap: the shipped instruction to change no file and commit nothing is the only guard in this task, and the evaluation profile stays as it is.
  Follow-up work outside the run, filed as the board note goal-evaluation-followup-0364af (Halt an evaluation run whose branch changes a repository path).
<!-- /lym:ruling arbiter-r1-0364af -->
