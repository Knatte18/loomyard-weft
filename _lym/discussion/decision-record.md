## Goal

```markdown
## Rules (operator, 2026-12-15)

Both hold for every lym hub.

1. A `research` note is never carried out by the orch or any other session by hand, a trial included:
   it becomes a task, so its work runs as a run and shows as running on the board.
   A study, bench, spike or measurement takes profile `research`;
   a trial, walk or test drive against a real hub takes profile `driver`.
2. A rule the operator gives for every lym hub goes into lym's shipped instruction text, through a task,
   never into a hub's own heddle entry.
   Only a rule for one hub goes into that hub's entry.

## Change

- In `internal/heddleengine/board-policy.md`, rewrite the Tasks bullet on a `research` note,
  which says only to promote it to a darn task with profile `research` and release it, to carry rule 1.
- In the `lym-orch-rules` entry of `internal/heddleengine/shipped.json`, add rule 2 as one line,
  and widen its line "Never run a trial or a Python program yourself" to cover a `research` note as rule 1 says,
  or point it at the board policy.
- Change any test that pins either text.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Rule 1: what counts is that the work shows as running on the board

Decision: Rule 1 reads: a research note's work, a trial included, runs only where the board shows it running. It becomes a task, profile research or driver, whose run does the work; or, when a dedicated agent does it instead, the entry is first marked on the board as running under that agent, and cleared when the work ends. A note that only stands waiting while someone works it is the failure the rule forbids.

Rationale: Operator, 2026-12-15: a dedicated agent may do research, but the board must show it running; R2 stood as a waiting note while it was worked, so the operator could not see it ran.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
