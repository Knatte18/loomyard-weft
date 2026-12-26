## Goal

```markdown
Read `docs/research/hub-several-languages.md` first: tasks 1, 3 and 5 of its list are this task.

- Derive one scope per language of the listed tiers, and hand each tier only its own language's targets.
- Follow the study's five rules for each changed file, in order. The operator chose on 2026-12-26 that a source file of another hub language is skipped before landing.
- A tier may declare further input files, for what no import shows. A change to one runs the tier whole.
- `lacksCode` and the card seeds are judged per tier.
- A tier that names no scoper, but whose counter belongs to another language than `gate.scoper`, runs whole.
  Today a pytest tier in a Go hub is given Go directories and passes with no test run. The study's trial shows the case; prove it closed for Go with Python and for C# with Python.
- The Go extras of `internal/gatecli`, such as the guard tests, `//lym:only` and the comment lint, are on when any tier is Go, and act on Go tiers only.

Landing still runs every tier whole.

Operator decision (2026-12-26): it must hold for any combination of languages, more than two in one hub included, whichever of them `gate.scoper` names, and for every language lym is extended with later. Read the languages and what differs between them from the language table in `internal/langtable`, and name no language in the code that chooses between them, so that a new language works beside the others once its row and its own scope derivation exist. Prove it with a test that goes over every row of the table, so a new row is covered with no edit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - landing-narrowing-skips-other-languages (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-abc0de -->
- Ruled by arbiter on 2026-12-26, on finding F5, at round 1 at Code-Bouncer of run gate-scope-per-language: Keep landing as it was before this change, the finding's second choice: on a gate key of scope all, gate.tiers.<tier>.diff_only, gate.risk.low_paths and --tier0-base narrow only tiers of the row gate.scoper names, and every tier of another row runs whole; there a changed source file of another hub language that the row cannot place makes the narrowed tiers run whole instead of being skipped, while a file the row can place, such as one under a Go package directory, still narrows as before, and inert files and input_paths keep their current handling. Apply it in narrowDiffOnlyTiers, narrowOwnDiffOnlyTiers, narrowTiersByDir and tier0BaseScope in internal/gatecli/scope.go without changing the computed, --base and --card forms, name no language in the choosing code, correct the comments there, docs/languages.md and the diff_only and low_paths texts of internal/gateslot/template.yaml to match, and add a flow case to internal/gatecli/scopes_integration_test.go in a hub of two languages that fails when a diff_only tier skips the other language's source or a tier of the other language narrows at landing.
<!-- /lym:ruling arbiter-r1-abc0de -->
