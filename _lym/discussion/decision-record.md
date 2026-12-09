## Goal

```markdown
## What was decided (operator, 2026-12-09)

Bench whether a lean arras costs less than a darn for the same work, at a quality as good.
`docs/research/tokens/spend-2026-12-02/report.md` puts the darn writer on Opus at about a quarter of a week's spend.

- Arm D: darn, writer `opus[medium]`.
- Arm L: arras with profile `lean`: a one-shot plan writer, `opus[medium]` with no lens fan and no plan review rounds,
  and Weaver on `sonnet[medium]` implementing and running the gates.
- Both arms run with the Code-Review perch off (`loom.code.max_bounces=0`) and drift off: the perch is the same in both, so it is left out.
- Quality must be compared, not only cost.

## Inputs and cap

- 2 tasks that landed as darn runs between 2026-12-02 and 2026-12-08, each changing about 200 to 800 lines of Go,
  with a stored decision record, chosen from different packages.
- Each arm runs once per task from the task's parent commit before its landing, with the task's decision record as given:
  4 runs in all, no repeats.
- Each arm runs in a bench worktree made from this task's worktree with `lym fabric add`, and is never landed.

## Measures

- Cost per run by row and model, from the transcripts, at API list prices; awake minutes.
- Gate results: tier0 to tier2 of the changed packages, through `lym gate test`.
- Quality, judged blind: per task, one `opus[high]` judge session gets the decision record and the two diffs labelled X and Y in random order,
  with the landed change as a reference it does not score.
  It scores each diff on meeting the decision record, correctness, tests, and fit to the code around it,
  and lists each defect it finds with file and line.
  2 judge sessions in all.
- Size of each diff, and how far it strays from the decision record's scope.

## Report

In `docs/research/`: the table of cost, time, gate results and judged quality per arm and task,
and whether lean arras is a fit for some tasks, and which, or not.
No code or config change in this run.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-09): Who runs the bench arms

Decision: The task's agent makes the 4 bench pairs with lym fabric add from its worktree, starts each arm with lym loom start paused after its implementer row (no review, drift or landing, at most two at a time), runs the two judges as opus[high] Agent-tool subagents, runs the 12 gate calls itself in the foreground, and picks the 2 tasks within the record's bounds.

Rationale: The hub rule gives bench worktrees to the task's agent, and an arm paused after its implementer row measures only the writer and implementer the bench compares.

### Added after Discussion (parent, 2026-12-09): Arras arms start from a hand-written status

Decision: The task's agent starts each arras arm by hand-writing the bench pair's first status.json, with the decision record on disk in the pair, and states the hand-seeding in the report's method section; no board entry is filed for a bench pair.

Rationale: lym board upsert --record-file refuses an entry with no stored record, and board entries for throwaway pairs widen the run's scope; the 2026-11 plan-split bench seeded its pairs the same way.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
