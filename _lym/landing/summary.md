# Evaluate a project's approved goal until it is reached or stalls

Once the operator has approved a project's goal, nothing yet said whether the work had reached it.
With this change an independent run tries the built program against each check,
files what is missing as notes, and code settles from its answers whether the work goes on.

## What changes

- **When an evaluation starts.** The dobby files and releases one when a task of the project has run since the last evaluation
  and nothing in the project waits to be done: no task, no Sketch and no note marked as needed.
  Entries that are parked, or that wait on a step of the operator's, hold it back no longer.
  It is filed at every autonomy level, as recurring notes are.
- **What runs.** An ordinary darn task on the new run profile `evaluation`, with the instruction `lym board policy evaluation` prints.
  It changes no file, follows `.claude/skills/verify/SKILL.md` in the project's own repository,
  and records its answers with the new verb `lym board answer-goal`: passed, failed or not tried, each with evidence.
  The first evaluation also makes a broad search with several agents; later ones test the checks and the first one's findings.
- **The notes.** A note's new field `goal_need` is `needed` or `can_wait`.
  Triage leaves out one that can wait, and the board refuses to make a task of it until the goal is reached, except from the operator.
- **What the answers settle.** The goal is reached when every must has passed and every should has passed or is accepted.
  A check that failed after passing is listed first, and a must that failed twice in a row is marked as stuck.
  Two evaluations in a row without progress stop the work as a used-up budget does, until the operator approves the goal afresh.
  `lym board goal` shows all of it, and the orch is told each result once.
- **The end.** `[beam drained]` waits until the goal is reached or a limit has stopped the work.
  The orch then writes the operator a final report before it prepares the landing, and the work waits for their approval.

## Design decisions

- An answer counts only while its check reads as it did when it was tried, so a reworded check must be tried again.
- The first evaluation is what later ones are measured against, so it never counts as one without progress.
- A new evaluation is due for any run started after the last evaluation started, so work done while it ran is evaluated too.
- Before the first evaluation a task done before the approval counts as work to evaluate, but a done `motif` task does not, since it builds nothing.
- The knock-off for a must that cannot be reached is the orch's judgement: code only marks the check as stuck,
  and the goal policy tells the orch to park only the entries that work towards that check.
- That an evaluation changes no source file rests on its instruction; no guard enforces it.
- Turning auto off when a goal is reached is not part of this change. A stall turns it off, since it travels as a reached limit.

## Tests

`internal/boardengine/goalevaluation_test.go` is new, with `TestStandingOf` over what the answers settle
and `TestEvaluationRounds` over filing, answering and marked notes. No test of the package covered evaluations.
The other cases are rows or assertions in existing tests.

The tests were compiled and vetted but not run while the change was written, and no evaluation has been tried on a real project.

## Merge danger

**Door:** one-way
**Blast radius:** board
