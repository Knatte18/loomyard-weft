```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for everything that calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Affected set per change**
- **`keptRecordPath` / `keptReportPath` renamed to `KeptRecordPath` / `KeptReportPath`:** every call site in `internal/burlerengine/parentreview.go` was updated, and a repository-wide grep finds no remaining lowercase references. Doc openings were updated. Covered.
- **`ReadParentAskCopy` added and `readKeptParentAsks` moved onto it:** callers are `readKeptParentAsks` and `judgeAskCopies`. The lock comes from the same `TrackedFileLockPath` the writer `keepParentAsks` uses, so the read creates no new lock location. `pattern/PATTERN-sole-parsers.md` does not list `asks.json`, and the guard reuses burlerengine's own reader. Covered.
- **`TakeJudgeSnapshot` now copies the kept ask record to `asks.json` in the snapshot directory:**
  - its own doc comment was updated;
  - the package summary at `internal/driftengine/doc.go:106` was **not** updated (finding 1);
  - `deps.go` `JudgeParent` doc is not updated (finding 3);
  - envkit's empty `JudgeParentSeat{}` keeps no copies, so nothing changes there;
  - production `driftwiring.go:176-177` sets `Files`, so the copy is taken.
- **`Changes` exemption of the kept ask copies:**
  - the `Changes` doc comment was updated;
  - the package doc at `doc.go:111-116` was updated but overstates the exemption (finding 2);
  - `changedSince` in `verify.go` consumes the result without needing a change;
  - `pattern/PATTERN-run-records.md`, the "Kept run records" rule, still holds: the guard reads the copies and never writes them.
- **PATTERN entries:** `driftengine` already imports `burlerengine` in `judgeparent.go`, so no new import edge was added. `PATTERN.md` exists, and this round declares no PATTERN changes. Nothing to land.
- **Commit messages:** the `Root-Cause:` trailer on 92e261dd0 names the defect the diff removes, the narrow exemption in `JudgeSnapshot.Changes`. No `Pattern-Departure:` trailer, no loosened check, and no `Loosened-Check:` trailer needed. Covered.
- **Stencil wording:** no stencil changed.

**Findings**

1. **LOW, consistency** — `internal/driftengine/doc.go:106`. The package doc still says `TakeJudgeSnapshot` "records the state of both checkouts, the decision record and the capture's scratch directory". After the diff it also copies the kept parent-review ask record, and lines 111-116 of the same section depend on that copy. Evidence: `doc.go:106`; `judgesnapshot.go:196-229`.
2. **LOW, consistency** — `internal/driftengine/doc.go:111`. The doc reads "So are the kept copies of the parent-review asks, `_lym/kept/asks`", which says the whole directory is exempt. The code exempts only `asks.json` and the report copies of drift judge asks, and only while the record keeps every earlier ask in place. A report copy of a review ask in that directory is still named. The bound at line 116 has the same gap: it says nothing about keeping asks in place. Evidence: `doc.go:111-116`; `judgesnapshot.go:459-479`.
3. **NIT, consistency** — `internal/driftengine/deps.go:62-65`. The `JudgeParent` doc describes only the ask-to-parent seat ("Nil asks the parent nothing"). It now also tells the judge snapshot where the kept ask copies are: a nil seat, or one with no `Kept` directory, means no copy is taken and the guard exempts no ask copy. Evidence: `deps.go:62-65`; `judgesnapshot.go:423-429`.

I created no throwaway repository.

Tool calls:
1. Grep across the repository for docs and callers of the guard, the kept ask paths and the old lowercase names. The manifest did not cover docs or specs outside the diff.
2. `deps.go`, `burlerengine/doc.go` and the guard tests, plus a docs/specs search and a check for `PATTERN.md`. I needed the `JudgeParent` field doc and the burlerengine doc on kept copies.
3. `deps.go:58-70` and the `pattern/` backgrounds for sole-parsers, run-records and leaf-packages. These were needed for the repository's-own-rules check.
4. `driftengine/doc.go:98-118`. The diff showed only the changed hunk; I needed the unchanged summary line around it.
