## Goal

```markdown
Operator decision (2026-12-26): a recurring note must not stand on the board as an ordinary `enhancement` note.
It gets a type of its own.

Today a note with `recur` keeps the type label it was filed with, so it takes that type's handle letter and stands in that type's group.
It then looks like an idea that nobody has triaged, though the board files a released task from it each period.

## What to build, for every hub

- **Type.** A built-in note type `chore`, handle letter C, beside the built-in types `user` and `dossier`.
  A note with `recur` is a chore, and a chore always has a `recur`.
  Treat a hub whose own type label already takes the letter C the way the other built-in types treat such a clash.
- **Move of what exists.** A note that has `recur` under another type label becomes a chore by itself, with no hand edit.
  It keeps its slug, body, `recur` and `recur_filed`, so the move files no extra task.
- **Group.** Chores stand in a group of their own, last among the notes, in `lym board list --text`, the rendered README and the hub view's board.
- **Line.** A chore's line gives its period, when it last filed a task and when it files the next, such as
  `weekly, last 2026-12-26, next 2026-12-28`.
  `recur_filed` holds only the period's key, so store the date of a filing where that is needed.
- **Filed tasks.** They run as today, with the same recipe and profile rules, and name the chore they came from on their entry.
- **Triage.** Triage and the sweeps leave chores alone, as they leave recurring notes alone now.
- **Texts.** `lym board entry-types`, `lym board policy notes`, the `ly:board` skill and `lym heddle glossary` name the type where they list types.

Who may set `recur` stays as it is.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-26): A chore's filing time can be chosen, and its line shows it

Decision:

The operator can choose when a chore files its task, and the chore shows it.
A chore takes a day and a clock time beside its period: a clock time for daily, a weekday and a clock time for weekly, a day of the month and a clock time for monthly.
A day the month lacks means its last day.
The time is the local time of the machine whose dobby files the task, and the period is then read in local time too, in place of UTC.
A chore that names no day or time keeps today's filing: at the first check of a new period.
A time that passes while the machine is off or the dobby is down is made up at the first check after it, once.
A change of the period, day or time files nothing by itself for a period that already has its task: the next filing is the next chosen time.
The choice is set through `lym board upsert`, by the operator or an orch only, as `recur` is, and a value that does not read is refused with the forms it takes.
The chore's line in `lym board list --text`, the README and the hub view gives the chosen time and the next filing with its date and clock time, such as `weekly on Monday 06:00, last 2026-12-26, next 2026-12-28 06:00`, and `lym board get` returns both.

Rationale: The operator said in chat on 2026-12-26 that a chore must show when it is filed and that the time must be possible to choose. The forms, local time and the make-up rule are the orch's reading of that.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - replay-clear-recur-refused-after-label-change (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
