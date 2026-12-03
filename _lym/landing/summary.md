# Research reports carry a status preamble; studies get a research profile

## Why

A report under `docs/research/` said what it measured, but not when it ran, against which commit, who wrote it, or whether anything came of it.
An outside review cited two reports whose problems had long been fixed, because nothing in them said so.

## What changes

- **The preamble.** `docs/research/README.md` defines one preamble for every report it lists:
  a fenced `yaml` block right under the title with `date`, `commit`, `by`, `status` and `outcome`.
  `status` is one of `open`, `acted-on`, `declined` and `superseded`;
  a declined outcome says why, and a superseded one links the study that replaced it.
  A field the sources do not give is written `unknown`.
  The outcome line under each title moves into the block; the index entry keeps its outcome.
  The README states that a landing which acts on, declines or replaces a study updates the preamble and the index entry together.
- **Every listed report gets it** (194 reports; the README is the 195th changed file under `docs/research/`).
  Nothing else in a report's text changes,
  except that `burler/burler-fork-review-audit-2026-10-16/report.md`, which opened with a yaml block of its own above its title, now opens with the title.
  The statuses come to 148 `acted-on`, 25 `declined`, 15 `open` and 6 `superseded`.
- **A `research` run profile** for studies, benches and spikes.
  It takes the `docs` profile's darn block with an `opus[medium]` writer and `report_dir: docs/research`.
  The `docs` profile drops `report_dir` and stays for documentation changes that write no report.
  The darn report passage (`contracts/stencils/darn/darn-fragment-report.md`, filled by `reportPassage` in `internal/darnengine/spec.go`)
  now has the writer open the report with the preamble that `<report_dir>/README.md` defines, at `status: open`.
- **What names `research` in place of `docs`:** the shipped board policy (`internal/heddleengine/board-policy.md`),
  the raddle agent's rule for a part that only measures, the retro task's profile (`retroengine.TaskProfile`),
  and the bench-pair guard of `lym fabric` (`benchPairAdmitted` in `internal/fabriccli/roleguard.go`), which now admits a darn writer on a `research` run.
- **The check.** `PATTERN-research-preamble`, enforced by `cmd/lym/researchpreamble_test.go`, refuses a listed report with no preamble under its title,
  a missing, extra or malformed field, a status outside the four, a declined outcome with no reason, or a superseded one with no link to an existing file.
  It also refuses an index entry with no outcome line, or one whose outcome disagrees with its report's status.
  It carries `//lym:guard` and `//lym:watch` on the research files, so a change to the reports runs it.

## Design decisions

- **How an index outcome agrees with a status.**
  An `open`, `declined` or `superseded` study's index outcome opens with that word;
  an `acted-on` study's opens with none of the three.
  That makes "disagrees" mechanical without parsing the prose.
  Eight index outcomes gained a leading status word for it, their text otherwise unchanged:
  six became `superseded` (two early Astra benches, the hand-built Codex darn-writer replay, the Plan writer audit, the task runtime comparison and the per-role token report),
  each preamble linking the study that replaced it,
  and two that proposed nothing (`fabricengine-per-test-times-2026-11-07`, `fabric-test-cuts-remeasure-2026-11-08`) became `declined`.
- **Where each field came from.**
  `date` and `commit` are the report's own where it states them (a dated title, a "Measured" line, a stated base commit or build),
  otherwise the date of the commit that added the report and that commit's parent, the `main` commit the study forked from.
  A few reports state a commit that does not resolve in this repository; those keep the stated value.
  `by` is the landing slug and the writer session's model from the run's archived records,
  otherwise the writer the report or its adding commit names, otherwise `unknown`.
  No person's name is written.
- **`outcome` is one folded string** (`outcome: >-`), so prose with colons and backticks stays valid YAML under semantic line breaks.
- **The bench-pair guard follows benches to `research`** rather than admitting both profiles, since `docs` no longer covers benches.
  A run already seeded on `docs` that makes bench pairs would now be refused; none is in flight.
- **No config reinterpretation for `profiles`.**
  The hub reconcile already follows the template where a hub still holds the earlier value,
  so `docs.darn.darn.report_dir` drops and `research` appears; a hub that set its own `docs` report directory keeps it.
- **Hub rules outside this repository** still send explorations to `docs`: the `research` label's description in the hub's `board.yaml` and a line of its orch rules.
  They are not in this repository and need a hand edit; the hub's rendered `HEDDLE.md` follows the shipped board policy when it is next rendered.

## Merge danger

**Door:** two-way
**Blast radius:** darn
