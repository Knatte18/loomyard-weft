# Name scribe's code skills in presets, docs and hub configs

The scribe plugin replaces each `<language>-comments` skill with `<language>-code` and is retiring its `<language>-build` skills.
lym's presets, docs and hub configs move to the new names,
so scribe can remove the old skills once every machine runs a lym with this change.

- The Python and TypeScript presets set the language's `-code` and `-testing` skills, and no build skill.
- Reconcile rewrites each hub's `language.yaml` once.
  Every `scribe:<language>-comments` becomes `scribe:<language>-code`, listed once,
  and every `scribe:<language>-build` leaves the skills list.
  The hub's orch gets the usual reconcile notice of what changed.
- The template comment on `language.skills`, the code-review rubric and the docs name the new skills.
- `loom-fragment-test-economy.md` keeps only what lym adds to scribe's `testing` skill.
  `PATTERN-test-speed.md` says where each part of the rule now stands.

## Design decisions

- The rename also covers names inside comments of a hub's `language.yaml`.
  Reconcile does not refresh the comment of a key the hub has set,
  so a hub whose file carries the old template comment keeps its sentence about build skills.
- The rewrite matches any language name, so it holds no list of languages.
- A file that only needs the rename keeps its text.
  A file that loses a list entry is re-encoded, which drops blank lines between keys and any comment on a removed entry.
- The `discussion` role now loads `scribe:testing`.
  Its brief includes the test-economy text, which leaves the general rules to that skill.
  A hub that sets its own skill list for any role that writes, plans or reviews tests has to name `scribe:testing` in it.
- The rewrite is tested in the existing walk over a stale hub, `TestEnsure_StaleWalk`,
  whose second walk must land no commit.

## Check by hand

- Before a machine takes this version, update its installed scribe plugin to one whose `-code` skills hold the comment rules.
- `RenameScribeSkills` in `internal/languageconfig/reinterpret.go`: when the rewrite empties the skills list,
  it writes `skills: []` and keeps the key line's comment.
  No committed test covers this, so check the `len(kept) == 0` branch.

## Merge danger

**Door:** one-way
**Blast radius:** skills
