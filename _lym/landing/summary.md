# Research: state what came of each study

A report under `docs/research/` records a weakness at one date and is never rewritten when the code changes.
Nothing beside it said what came of it, so an outside review read fixed findings as current weaknesses.

## What changes

- Each study's report gets one `Outcome:` line under its title, and its entry in `docs/research/README.md` ends with the same line.
  It says what changed because of the study, with the commit or landing slug, or that it was declined or is still open.
  The rest of each report is unchanged.
- Studies the index did not list are added, under new sections where none fitted.
- The index's introduction states the rule: the landing that acts on a study writes or rewrites its line in both places.
- A new report, `docs/research/research-index-outcomes.md`, says how the outcomes were read and what the cited studies led to.
  Over the reports that existed before it, 11 read `open`, 23 `declined` and 154 name a change or why none was needed;
  many of the last group also name an open part.

The studies the outside review cited:

- Review-setup audit: lens and light-profile changes and machine checks landed,
  and a later review round's new finding must now be blocking and on a changed file.
- Plan writer bench: the twill plan stays the default, and a run profile can turn its lens forks off.
- Run stops: a settlement table has the driver retry known stop classes.
  The quiet notice still fires for the two correct waits the study names.
- Network traffic: answered on the run-stops line by the background pusher,
  which pushes a target at most once per interval, so commits reach origin in clusters.

## Design decisions

- The outcome sits on its own continuation line of the index entry, so it can be rewritten without touching the description.
- The review-setup audit was read as review rounds feeding on the fixer's text, since fixed by fork-based reviewers and fixers.
  The forked fixer self-check (`005be19f8`, `4bf8eb40b`) predates the audit,
  so its line also names the bound on later rounds (`44431fefa`), which landed after.
- A study with nothing found that acted on it reads `open`.

## To check by hand

- The lines rest on commit messages, diffs and the current code, gathered topic by topic without a second read of each.
  Sample the lines of any study that matters to an outside reader.
- A few lines rest partly on a hub's configuration or records, which this repository does not hold,
  such as the gate settings named in `docs/research/speed/gate-slot-count-2026-11-30/report.md`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
