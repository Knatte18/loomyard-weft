# Ship two rules: a research note runs as a task, and every-hub rules go into shipped lym

`shipped-research-and-hub-rules` · Task · enhancement, heddle, board · starting · Worktree-Create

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
