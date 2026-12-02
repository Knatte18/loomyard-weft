# Card 10 — pattern-retention

**Edit:**
- `PATTERN.md`

**Extends:**
- `pattern/PATTERN-run-records.md`
- `pattern/PATTERN-pair-remote.md`
- `pattern/PATTERN-sole-parsers.md`

**Intent:** D7 and the record's `## PATTERN changes`: archive tags are kept forever, and the kept run records are named in PATTERN.

`PATTERN.md` replaces the overview lines of `PATTERN-run-records` and `PATTERN-pair-remote` with these, verbatim:

```markdown
- `PATTERN-run-records` — Writing a run's friction note, usage or project record: only its one writer (`internal/friction`, shed's usage writer, `lym loom decision add` or `replace`); findings, ask answers, fixer and fix review reports, the landing record and the index row are tracked. (test) — [background](pattern/PATTERN-run-records.md)
- `PATTERN-pair-remote` — Pushing run records, tearing down a pair or deleting an archive tag: the code branch follows the records side via the background pusher no transition waits for; remote steps hold the slug's teardown lock; teardown only via `internal/pairteardown`; archive tags are never deleted. (test) — [background](pattern/PATTERN-pair-remote.md)
```

Backgrounds:
- `pattern/PATTERN-run-records.md` gains a section "Kept run records": a run's Code-Review findings, parent-review ask record and reports, landing fixer and fix review reports, landing record and index row are tracked records under `_lym/`. The copies live in the kept directory, `_lym/` + `lymdirs.KeptDirName`, which the status commit stages and whose `.tmp-*` names the records repository's exclude line keeps out. Each has its one writer: `internal/burlerengine`'s ask record update, `shedrun.KeepLandingReport`, `shedrun.WriteLandingRecord` and `shedrun.WriteIndexRow`. It also records that a review artifact added later, such as a Describe reviewer's findings, is kept in the run's tracked records. Held by review alone.
- `pattern/PATTERN-pair-remote.md` gains a section "Archive tags are kept": no code deletes an `archive/<slug>/*` tag, locally or on origin; `CleanupRemoteWarp` pushes the tags origin lacks and deletes none; `lym report landed` reads them. Held by review alone; the code review reads each diff for a deletion of an `archive/` tag.
- `pattern/PATTERN-sole-parsers.md` adds to its format list: "A run's index row: `internal/shedrun`, through `ParseIndexRow`, with `WriteIndexRow` its one writer; the landing record through `ReadLandingRecord` and `WriteLandingRecord`."

No test is planned: D7's criterion is a review criterion, and the PATTERN text is static prose.

**ImpactSummary:** Two PATTERN overview lines change to the decision record's text and three background files gain a section or a list line; no code changes.

**Commit:** 10: State the kept run records and the archive tag retention in PATTERN
