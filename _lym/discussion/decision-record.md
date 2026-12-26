## Goal

```markdown
Read `docs/research/hub-several-languages.md` first: task 8 of its list is this task.

- A farm run goes in the language of its tier, with no hand-set name in `gate.farm.toolchains`.
- The packages and toolchains offered are derived from the tiers. A Python tier in a hub whose first language is another gets its wheels.
- An unreadable toolchain keeps only that language's tiers at home, and the kept-off check judges the tier's language.

A farm or caller of an earlier build must keep working with the new one.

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
  - frame-cap-depends-on-language-order (class design, severity MEDIUM, open in rounds 1)
  - gate-status-hides-row-refusal (class design, severity MEDIUM, open in rounds 1)
  - other-language-slow-fetch-ends-farm-attempt (class design, severity MEDIUM, open in rounds 1)
  - per-row-test-skips-dependency-choice (class scope, severity MEDIUM, open in rounds 1)
  - unkeepable-toolchain-downs-whole-farm (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
