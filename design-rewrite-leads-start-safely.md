# lym rewrite: let the coordinator start its leads, ask how many, and check their skills

`rewrite-leads-start-safely` · Task · enhancement, cli, stencil · draft

Depends on: [`rewrite-rate-from-pilot`](design-rewrite-rate-from-pilot.md)

## Goal

The coordinator of `lym rewrite` can start its leads with no doubt about whether it may, how many, or whether they have their skills.

## What was seen

- `contracts/specs/rewrite-coordinator-spec.md` has each lead started with `lym shuttle run` as a background command,
  while the coordinator's own prompt says `Never start a background or detached process from the shell`.
  That rule stands in `contracts/stencils/engine/claude/edit-directive.md` and its codex counterpart.
- The spec allows 6 leads at once unless the operator says otherwise, but never has the coordinator ask.
- `lym shuttle run` skips a skill that does not load with a logged warning alone.
  Commit `75213d1de`, which gave it `--skill`, says the flag was not tried against a real session.
- No rewrite has been run with leads yet.

## The change

- Settle the two texts so that they agree:
  the coordinator may start its leads, and knows by which means, such as the background mode of its shell tool.
  Keep the rule against stray background processes for everything else.
- The agreement with the operator in step 1 of the spec also settles how many leads run at once, with 6 as the default.
- A lead checks that its skills are loaded before it starts a worker.
  When one is missing, it starts none, writes which in its report and ends.
- A round starts with one lead on one area.
  The coordinator starts the others once that area's blocks pass their checks.
