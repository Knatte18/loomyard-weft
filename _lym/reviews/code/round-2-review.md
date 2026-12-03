---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
    answer: No entry was added to the decision record since round 1, so no added entry settles it; carried as F13.
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
findings:
  - id: F13
    carries: F3
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:61
    summary: "Work item 3 asks that the hub rules which send an exploration to darn `docs` name `research` instead. The hub's `research` type label in board.yaml and a line of the hub's orch rules still name `docs`, and the summary records them as needing a hand edit. Both live in hub-wide config modules, board and heddle, which a task session may not write."
    fix: "For the hub orch or the operator to apply from the prime worktree: in the hub-wide `board` module, set types.research to \"a measurement, bench or study; runs as darn with profile research, never as loom\" through lym config board; in the hub's heddle orch rules, change the line that sends an exploration to profile `docs` so that it names `research`, through lym heddle set. Alternatively, accept the gap and keep the summary's note that these need a hand edit. The code in the diff stays as it is either way. Unverified: the current text of both hub settings, which live outside this worktree and were not read this round."
---

### [MEDIUM] Hub rules outside the repository still send explorations to `docs`

**Location:** `_lym/landing/summary.md:61`
**Issue:** Carried from F3, held by the parent with no added entry to settle it.
Work item 3 of the board entry asks that the board policy and the hub rules sending an exploration to darn `docs` name `research`.
The shipped board policy, the raddle rule, the retro profile and the bench-pair guard now do;
the summary states that the hub's `board.yaml` `research` label and a line of the hub's orch rules still name `docs`.
Both are hub-wide config, outside a task session's write surface, so the change is the parent's to apply or to accept as a gap.

## Round 2 checks

- **F1, `TestDarnSpec` report row.** `wantAfterStep4` holds `reportPath` and `reportIndex` alone, both values `reportPassage` fills through `stencil.Fill`; no static stencil prose is pinned.
- **F2, report passage without an index.** `darn-fragment-report.md` now makes the preamble and the index listing conditional on the index defining a preamble.
  For a `darn.report_dir` whose `README.md` is absent or defines none, the remaining instruction is the report path and the commit,
  and the `open` sentence then has no place to apply, which a writer can follow.
  `internal/darnengine/doc.go`, the `DarnTable` doc and the `reportPassage` doc carry the same condition.
- **F3.** Carried as F13.
- **F4, Merge danger.** The Door reads `one-way` and Blast radius `darn`.
  The diff drops `report_dir` from the shipped `docs` profile, which the seed-only reconcile follows on a hub that left the entry as shipped,
  and narrows the bench-pair guard to `research`; both reach darn runs only (the guard admits only a darn writer, and the retro task, the board policy and the raddle rule select darn profiles), so `darn` covers what the diff can break.
- **F5.** The roleguard.go header, the `readerVerb`/guard doc block, `benchPairAdmitted`, `injectedPathsAreOwn`, `internal/fabriccli/doc.go` and `internal/battenshed/doc.go` all name `research`; a grep for bench-pair comments naming `docs` under `internal`, `cmd`, `contracts` and `pattern` finds none.
- **F6.** README line reads "ends with the study's outcome, which may be shorter than the preamble's".
- **F7.** `researchPreambleProblems` refuses `outcome: unknown`, the `UnknownOutcome` row covers it, and the PATTERN's Enforcement names it.
- **F8.** `linksAnotherFile` counts a link only to an existing non-directory that is not the report itself, the fragment cut first; rows cover a missing file, the report itself with a fragment, and a directory.
- **F9.** `parseResearchIndex` returns misshapen link list items, and `researchPreambleFailures` fails each by line; the row covers `*`, a titled link, `+`, a numbered item, a double space and a bracketed name. Every entry the main pattern matches is read and checked, an unreadable one failing.
- **F10.** Fourteen preambles read `by: Claude, model unknown`, and `fabric-core-remeasure-2026-12-01.md` reads `fabric-core-records-guards, weaver on claude-sonnet-5-5`.
- **F11.** The row compares exactly after cutting yaml.v3's text at `: yaml: `; the commit carries a `Loosened-Check:` trailer naming the library text it no longer pins.
- **F12.** The Enforcement paragraph reads "a missing, extra or malformed field".

`lym gate test ./cmd/lym -- -run TestResearchPreamble` passed at tier0, 20 of 20.
No new BLOCKING defect was found on the changed hunks.
