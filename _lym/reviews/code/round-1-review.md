---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/heddleengine/overview.go#overviewPlace.object
    summary: an unvalidated store entry aimed at both a text file target and a JSON-object target forms a mixed group that object() reads from targets[0] alone, so its section shows the JSON as markdown text under a reach line ending in "What heddle merges in, with the entry that sets each key:" with no object after it
    fix: "In internal/heddleengine/overview.go, make `overviewPlace.object` report whether every target in `place.targets` is `JSONObject` (for example `!slices.ContainsFunc(place.targets, func(target Target) bool { return !target.JSONObject })`), so a mixed group renders as text. Give `placeReach` the place's object flag and have it end a JSON-object target's line after \"a key the file holds that heddle never set stays.\" when the place is not an object place, so the trailing \"What heddle merges in...\" line shows only above a folded object. No test change is asked: a mixed entry reaches the store only by hand edit, and the overview is read by people alone."
---

### [LOW] A mixed text and JSON-object group reads its kind from its first target

**Location:** `internal/heddleengine/overview.go:67` (`overviewPlace.object`), with `placeReach` at `overview.go:208` and `objectPlaceText` at `overview.go:325`.

**Issue:** `ValidateEntry` refuses an entry that names a JSON-object target beside a text target on every write and replay path, but loading a store does not validate it, and `foldObjects`'s doc names a hand-edited store as a real source of such text.
An entry aimed at `claude-file` and `claude-settings` gets rows [0,3]; `targets[0]` is `claude-file`, so `object()` is false and the entry shows as a markdown fence.
`placeReach` still emits the JSON target's two-line reach, whose second line promises an object that never follows.
Before the diff, that entry showed under `CLAUDE.local.md` and, folded, under `.claude/settings.local.json`.
What lands in the worktree files is unaffected: only the overview's wording is off, for an input lym's own writers never produce.

## Holistic review

- Goal: each entry shows once, in one row and one section naming every file it reaches, and the worktree render paths (`render.go`, `settings.go`, `target.go`) are untouched.
  The section for an `agents-file` entry is titled "`CLAUDE.local.md` and `AGENTS.override.md`", as the Goal's example asks.
- Ordering: `slices.Compare` puts [0] before [0,1] before [1], so `CLAUDE.local.md`'s own entries precede the shared section and a codex-only section follows it; no two groups share a row set, so the stable sort is deterministic.
- `placeTitle`, `joinedList`: every group has at least one row, so the empty-list path is unreachable; a mixed file-and-prompt group reads "`CLAUDE.local.md` and system prompt of every orch session", which is correct.
- `placeReach` drops a repeated delivery line, so two plain files share one "Rendered at every worktree's anchor." line.
- `doc.go`'s added line matches the behaviour; the `engineterms_test.go` allow keys for `placeTitle` and `placeReach` still match their "system prompt" literals.
- Tests: `TestRenderOverview` asserts the once-only counts, the combined row and section, and the absent `AGENTS.override.md` section from literals; no new top-level test, nothing tautological, no loosened check.
- `lym gate test ./internal/heddleengine` passed at tier0: 142 passed, 0 failed, 4 skipped.
- The change description's claims hold against the diff; `two-way` with blast radius `heddle` fits, since `HEDDLE.md` is a human-read overview no binary parses.

## Rejected

- None of the forks' reports held a finding beyond F1.
