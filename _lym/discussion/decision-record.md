## Goal

```markdown
Read `docs/research/hub-several-languages.md` first: tasks 7 and 10 of its list are this task.

- The test-first check runs once per language of the changed tests. Today a fix tested in the hub's second language counts as having no test.
- A preset can add a language to a hub that already has one, as new tiers with their own `scoper` and `build`, and leaves the first language's settings as they are. Today a second preset overwrites them.
- `docs/languages.md` says how to set up a hub of two languages, in separate folders and mixed in one.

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
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - gate-key-covering-lowest-tier-skipped (class design, severity MEDIUM, open in rounds 1)
  - own-preset-changes-shared-gate-settings (class design, severity MEDIUM, open in rounds 1)
  - preset-lifts-python-guard-unreported (class consistency, severity MEDIUM, open in rounds 1)
  - preset-takes-over-billed-or-manual-tier (class design, severity MEDIUM, open in rounds 1)
  - testless-files-leave-language-unjudged (class design, severity MEDIUM, open in rounds 1)
  - unjudged-outranks-green-and-no-test (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-cff582 -->
- Ruled by arbiter on 2026-12-26, on finding F5, at round 1 at Code-Bouncer of run second-language-setup: Keep the order in joinRedFirstReports as built: changed tests the check cannot judge outrank green tests and a missing test of another language, and the gap that this lets such a fix pass is accepted, since the reverse would hold a fix tested in an unjudged language as having no test.
<!-- /lym:ruling arbiter-r1-cff582 -->
