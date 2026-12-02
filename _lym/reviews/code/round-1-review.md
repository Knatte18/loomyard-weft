---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/report.go:103
    summary: Inside a hub the report reads the records repository even when no reported slug is left, so a records-repository failure aborts a report that has no fixer row to show
    fix: "In runReportVerb (internal/gatecli/report.go:101-106), compute `slugs := reportedSlugs(records, slug, since)` first and call `readSlugFixers(location, slugs, since)` only when `inHub && len(slugs) > 0`; otherwise keep the empty fixerSection. Keep the error return for the case that does read, so a failed read is still reported and not swallowed."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:38
    summary: The blast radius names `gate`, but the diff also changes the shared fixer records reader behind `lym report fixers` (ComputeFixers now tallies through readKeptFixers), so a wrong change breaks that report too
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** gate` to `**Blast radius:** reports`, the one word covering both `lym gate report` and `lym report fixers`."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/doc.go:1
    summary: The package doc still opens by saying the package computes the reports behind `lym report`, while ComputeSlugFixers now serves `lym gate report` from refs its caller lists rather than from Open's snapshot
    fix: "In internal/reportengine/doc.go, change line 1 to `// Package reportengine computes the read-only reports behind lym report, and the per-slug fixer tally lym gate report shows.` (each command name in backticks) and add to the ComputeSlugFixers paragraph under the fixers section the sentence `It reads the refs its caller lists, not an Open snapshot.`"
---

The diff delivers what the board entry asks for.
Inside a hub, `lym gate report` now shows, per reported slug and run row, the fixer episodes with their time, hand-backs and timeouts.
They come from the kept fixer records at each archive tag and records branch of slugs this machine's tier run records name.
The fixers are a list of their own after the gate rows rather than columns on each gate-key/host row.
The change description gives the reason, and it holds: a gate row is keyed by gate key and host, so a column there would count a slug's fixers once per key or host.

On the focus entries:

- Dedupe: `ComputeSlugFixers` keys an episode by slug, row and strand.
  Tags come first, in `TagRefs`'s oldest-commit-first order, and branches after them, so the newest copy of a strand wins and nothing is double-counted or dropped.
  `TestComputeSlugFixers` pins this.
- `ComputeFixers` refactor: summing per row after appending gives the same tally as summing per file.
  `sortedKeys` keeps the old order, and the error paths still return wrapped with the ref name.
  `lym report fixers` output is unchanged.
- `internal/gatecli/report.go`: outside a hub, both lists are empty slices.
  Slugs with no fixer records get no row, and the slug list goes through the same `reportKeeps` filter as the rows.
  The one rough edge is F1.
- Docs: the help text, `gatecli` doc, `reportengine` doc and `docs/overview.md` match the behaviour, apart from the package-doc opening in F3.
- Tests: no tautological expected values.
  The engine test is one broad test, and the gatecli fixer assertion is a pass-through check from literals.

### [LOW] Fixer read runs with no slug to report

**Location:** `internal/gatecli/report.go:103`
**Issue:** `readSlugFixers` resolves the records repository and lists every tag and branch even when `reportedSlugs` returns nothing.
`BranchRefs` errors on any branch whose tip is no commit, whatever its slug (`internal/gitrepo/historyreads.go:99-101`).
So a records-repository fault can abort a report that had no fixer row to add.
Before this change, that report printed its gate rows.

### [LOW] Blast radius narrower than what the diff can break

**Location:** `_lym/landing/summary.md:38`
**Issue:** `ComputeFixers`, behind `lym report fixers`, now goes through the reworked `readKeptFixers` and tallies per row itself.
A defect there breaks `lym report fixers`, which the one word `gate` does not cover.

### [NIT] reportengine package doc names only `lym report`

**Location:** `internal/reportengine/doc.go:1`
**Issue:** The opening line and the one-ref-snapshot section describe the package as serving `lym report` over `Open`'s snapshot.
`ComputeSlugFixers` serves `lym gate report` and reads refs its caller listed.

## Rejected

- Lens code-correctness, `Finding.Tag` holding a records branch name: `ComputeTiming` already does the same for pair branches (`internal/reportengine/timing.go:396`), so this follows the package's existing convention.
- Lens code-tests, fold the `reportedSlugs` subtest into the main table: the main table's since row (`at - 24h`) keeps every slug, so folding loses the case where a since drops a whole slug unless that table's rows change. The subtest already sits inside the broad `TestGateReport`.
