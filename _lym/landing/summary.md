# Name scribe's code skills in presets, docs and hub configs

The scribe plugin replaces each `<language>-comments` skill with `<language>-code` and drops its `<language>-build` skills.
lym now uses the new names everywhere, so scribe can remove the old skills once every machine runs a lym with this change.

- The Python and TypeScript presets set the language's `-code` and `-testing` skills, and no build skill.
- Reconcile rewrites each hub's `language.yaml` once.
  Every `scribe:<language>-comments` becomes `scribe:<language>-code`, listed once,
  and every `scribe:<language>-build` leaves the skills list.
  The hub's orch gets the usual reconcile notice of what changed.
- The template comment on `language.skills` and the docs name the new skills.
- `loom-fragment-test-economy.md` keeps only what scribe's `testing` skill does not say:
  the test count and `lym gate baseline raise`, what makes a case critical, what a review fix may add,
  and what a review finding about tests must name.

## Design decisions

- The rename also covers names inside comments of a hub's `language.yaml`.
  Reconcile does not refresh the comment of a key the hub has set,
  so a hub whose file carries the old template comment keeps its sentence about build skills.
- The rewrite matches any language name, so it holds no list of languages.
- The `discussion` role now loads `scribe:testing`.
  Its brief includes the test-economy text, which leaves the general rules to that skill.
  A hub that sets its own list for that role has to add the skill itself.
- The rewrite is tested in the existing walk over a stale hub, `TestEnsure_StaleWalk`,
  whose second walk must land no commit. No new test function was added.

## Check by hand

Before a machine takes this version, update its installed scribe plugin to one that ships the `-code` skills.
Scribe's plugin version is still 1.1.0 in both the old and the new state, so check for the `golang-code` skill folder instead.

## Merge danger

**Door:** one-way
**Blast radius:** skills
