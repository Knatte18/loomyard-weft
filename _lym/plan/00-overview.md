---
format: 5
approved: false
language: go
---

# Plan: autonomy-levels-rules

Rename beam.autonomy's levels to `off`, `halts` and `full` and migrate stored values, extend `internal/stopclass`'s settlement table with action rows that every level-dependent Go branch asks,
render that table into the orch's autonomy role file and the overview, and add per-task triage cadence keys so every dobby triages the covered notes under its own beam, one line per level.

## Card Index

1 — autonomy-level-names — Name the levels off, halts and full in stopclass, refuse the old values, and add the stamped-level alias reader
2 — autonomy-level-migration — Rewrite stored true and false to halts and off in hub, worktree, local, run_settings and profile files
3 — settlement-action-table — Add the action rows and their verdicts to the settlement table
4 — run-sites-ask-table — Make the arbiter, circling accept, Bouncer, driver, ApplyAutonomy, drain and Slack-hook sites ask the table
5 — dobby-sites-ask-table — Make the dobby's chase, severe post, intake and the board's intake row ask the table; delete On
6 — triage-cadence-keys — Add beam.triage_cadence, triage_types, triage_batch_min and triage_batch_count as per-task settings
7 — role-renders-table — Render the table into role-autonomy.md and docs/overview.md and rewrite the role text and docs
8 — beam-triage — Give triage its own seams in every dobby, with D8's line rule and one line per level
9 — autonomy-table-pattern — Declare PATTERN-autonomy-table and enforce it with a scan test

## Shared Decisions

- The Go names follow the levels: `stopclass.LevelHalts`, `beamsetting.AutonomyHalts` and `dobbyengine.AutonomyHalts` replace the `On` names, and `dobbyengine.AutonomyLevel` becomes an alias of `stopclass.Level`.
  The hub's `language.rename_tools` is empty, so each rename is a delete and a create on card 1, which lists every caller.
- `stopclass.ReadStampedLevel` is the one alias reader of a stamped level.
  Go reads one stamped level: the dobby state record's last triage tick, which `dobbyengine.ReadState` reads through it (card 1), and card 8 keeps that tick's level.
  No config layer, `run_settings` or `lym config` set takes an old name; the config refusal names the new one from `dobbyengine`'s own rename map.
- A verdict maps to one behaviour at every site that asks a row: `operator` acts on the operator's word, `held` refuses, `lym` is lym acting alone, `none` and `setting` as card 3 says.
  `stopclass.Decide` takes whether the level read, and an unread level answers the row's unread column: `full` for the accept-held row, `off` for every other.
- `internal/stopclass` names no config key: a row's text carries `%s` placeholders for symbolic `SettingKey` ids, and `orchengine` maps them to names built by `configengine.KeyName` from named constants (card 7).
- A note under a park stays out of triage, as today; D6's covered-note conditions are added to it.
- No card files a task or writes this task's board entry, and no card writes a hub-wide config module; the operator sets loomyard's own `triage_types` in the prime's beam.yaml.
- Plan tier0 budget: the cards' tier0 estimates add about 9 seconds against the 60-second budget: cards 1, 2, 3, 4, 5, 6 and 7 under 1 second each, card 8 about 2 seconds and card 9 about 3 seconds.
- The change description says that a hub below `full` now receives `[dobby triage]` lines asking for proposals, and that beam.triage_cadence `off` stops them.
  Finalize's describer writes it from the branch's commits, so card 8's commit message carries that statement in its body.
- Every site that reads a level for the accept-held row reads whether it read, so an unread level answers that row's unread column `full` at the circling verbs, the Bouncer and the driver alike (card 4).

## PATTERN changes

- `PATTERN-autonomy-table` — adds: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go branches ask it and the orch's autonomy text renders it. (test)
