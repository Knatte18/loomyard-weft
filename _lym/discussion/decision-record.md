## Goal

```markdown
Read `docs/research/hub-several-languages.md` first: its design A, and tasks 2 and 4 of its list, are this task.
The operator chose that design on 2026-12-26.

- A tier in `gate.yaml` may set `scoper` and `build`. Without them it takes `gate.scoper` and `gate.build`, so a hub of one language changes nothing.
- The hub's languages are derived: `gate.scoper` first, then each other language a tier names. `covers` joins only tiers of one language.
- A tier's build runs once per distinct command and directory, also in the green record, the red-first checkout and the unused-imports check.
- Each tier line that writers are given names the tier's language.
- `pattern/PATTERN-language-table.md` says a hub names its row through `gate.scoper`: change it to match.

How a change's scope is computed for each language is `gate-scope-per-language`'s.
Until that lands, a tier whose scoper is not the hub's runs whole.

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
  - batch-key-drops-dependents-other-language-tier0 (class design, severity MEDIUM, open in rounds 1)
  - every-row-test-skips-scope-derivation (class scope, severity MEDIUM, open in rounds 1)
  - redfirst-skips-tier-own-build (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
