## Goal

```markdown
Read `docs/research/hub-several-languages.md` first: tasks 6 and 9 of its list are this task, without the Go extras of `internal/gatecli`, which `gate-scope-per-language` holds.
These places read the language of `gate.scoper` alone today. Let each read every language of the hub:

- the shell guard, so a run may start the interpreters of each hub language, `shuttle.deny_python` still respected;
- the exported session settings, merged over the languages;
- the trimming of build caches, and the machine setup report;
- `lenses.lens_set`, which becomes a list, each lens used only on files of its language; a single name still reads;
- a plan's glyphs, each judged by its file's language, so a plan over two languages needs no `language: none`.

Operator decision (2026-12-26): it must hold for any combination of languages, more than two in one hub included, whichever of them `gate.scoper` names, and for every language lym is extended with later. Read the languages and what differs between them from the language table in `internal/langtable`, and name no language in the code that chooses between them, so that a new language works beside the others once its row and its own scope derivation exist. Prove it with a test that goes over every row of the table, so a new row is covered with no edit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - dotted-unit-taken-for-source-file (class design, severity MEDIUM, open in rounds 1)
  - hubsetupneeds-untested-over-rows (class scope, severity MEDIUM, open in rounds 1)
  - none-tier-lifts-script-guard (class decision, severity MEDIUM, open in rounds 1)
  - python-refusal-texts-old-rule (class consistency, severity MEDIUM, open in rounds 1)
  - resign-arrow-one-reading (class design, severity MEDIUM, open in rounds 1)
  - self-glyph-read-in-plan-language-only (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-25d141 -->
- Ruled by arbiter on 2026-12-26, on finding F5, at round 1 at Code-Bouncer of run hub-languages-around-gate: Keep the code as it is, option (a): a hub with any language row that lists no source extension, a none tier or a scoper that names no row included, has no foreign-script guard, whichever row gate.scoper names.
<!-- /lym:ruling arbiter-r1-25d141 -->
