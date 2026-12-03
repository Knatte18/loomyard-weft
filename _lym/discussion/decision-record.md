## Goal

```markdown
Darn bundle of shuttle work (operator, 2026-12-03: mix everything together for fewer runs).

# Part: drop-session-color

### Seen (operator, 2026-12-03)

lym types `/color <name>` into every claude session it starts, and the orch watcher types it again after each context cycle,
so a `/color` command shows in every session's transcript.
The operator finds it not needed: Reed's status line at the bottom already colour-codes each strand.

### Wanted

lym stops typing the session colour.
The start colour in `internal/shuttleengine` (`typeStartupColor`, `typeColor`, the engines' `ColorSequence`)
and the orch watcher's colour step and reload colour step in `internal/orchengine` go,
with their tests and any config key that only feeds them.
Reed's segment colours in its status line stay.


## From issue #381

Imported from [issue #381](https://github.com/Knatte18/loomyard/issues/381).

## What happened

The shell guard refused whole commands that joined an `rm` of literal paths with a `$` elsewhere on the line.
It took two retries to untangle.

## Why it is abnormal

The guard's rule refuses `rm` on a computed path, one built from a variable or a command substitution.
Here the `rm` targets were literal, and the `$` belonged to another part of the command.

## What to do

Judge only the arguments of the `rm` command itself for variables and substitutions.
If the whole line must be refused, make the refusal say that the `$` elsewhere on the line is the trigger and that the `rm` should run as its own command.

Provenance: task `one-shot-comparison`, notes `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - creel-peer-reaped-change-outside-board-entry (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
