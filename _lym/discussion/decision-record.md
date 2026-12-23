## Goal

```markdown
## Goal

lym names scribe's skills by their new names, in its presets, its docs and every hub's config.

Scribe replaces each `<language>-comments` skill with `<language>-code`, for golang, python, csharp and typescript.
Its four `<language>-build` skills go, and the section "Before you are done" in `code-quality` takes over what they had in common.
The `<language>-testing` skills keep their names.
Scribe's task `skills-new-texts` adds the new skills and leaves the old ones in place.
Scribe removes the old ones only when told that a lym with this change runs on every machine.

## What to change

- **Presets:** the Python and TypeScript rows of `internal/langtable/languages.yaml` name `-code` and `-testing`, and no `-build` skill.
  Update the tests that pin those lists.
- **Hub configs:** reconcile rewrites each hub's `language.yaml`: `scribe:<language>-comments` becomes `scribe:<language>-code`,
  and `scribe:<language>-build` is dropped from the skill list.
  `RenameBoardPolicySkill` in `internal/agentconfig/reinterpret.go` is the model for the rename.
  A list that already holds the new name gets it once.
- **Template:** the comment on `skills` in `internal/languageconfig/template.yaml` names the new skills and no build skill.
  Reconcile brings the comment in an existing `language.yaml` along, if it does so for other keys.
- **Docs:** `docs/python-hub.md`, `docs/typescript-hub.md`, `docs/skills.md` and `docs/code-comment-conventions.md`.
  Reports under `docs/research` and recorded transcripts under `testdata` keep the old names.
- **Test economy:** cut `contracts/stencils/loom/loom-fragment-test-economy.md` down to what only lym has:
  the gate's test count, `lym gate baseline raise`, and what a review finding must name.
  Read scribe's landed `testing` skill first, and remove only a rule that skill states.
  A rule it lacks stays in the fragment.

## Done when

- A search for `-comments` and `-build` skill names finds only the rewrite itself, its test, `docs/research` and `testdata`.
- A reconcile over a `language.yaml` with the old names writes the new ones, and a second reconcile changes nothing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - rename-scribe-skills-empty-list-invalid-yaml (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
