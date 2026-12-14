```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what calls, reads, asserts or documents it, and checked that against the rules.

**Per change: what reads it, covered or not**

1. **`apply.js` window line gains an `output` field** (`internal/kwinplace/apply.js:134`)
   - Parser `ParseApplyReport` (`report.go:166-189`) decodes into `AppliedWindow`, which now has `Output` with `json:"output"`. Covered.
   - Apply recordings (`testdata/recordings/neve-apply*/journal.txt`) lack `output` and decode to `""`. `TestRecordings_EveryRecordingReads` (`recordings_test.go:240-270`) only checks that each recording parses. `requireTiledUnderPanel` (`recordings_test.go:90`) checks only zone and tiled. These are recordings of a real session and can't be re-recorded without a live KWin; the change description says this. Covered, no finding.
   - Live contract `TestContract_TheRealKWinAppliesAsRecorded` (`contract_test.go:304`) now asserts `Output == tilingOutput`. Covered.
   - `kdekit` (`internal/testkit/kdekit/kdekit.go`) has no apply window lines and no `zone`/`tiled` fields. Not affected.
   - `query.js` already reports `output` on its window lines (the query recordings carry `"output":"DP-2"`), so both scripts now use the same key. Consistent.
2. **New field `AppliedWindow.Output`** (`snapshot.go:142`)
   - Production readers: `logPlaced` only (`flow.go:371`). `reportUpdateFrom` (`flow.go:432`) reads only Desktops and Frame. `landedOn` (`retile.go:200`), which `seat.go:110` also calls, reads only Desktops. Nothing else is forced to change. Covered.
3. **New Info line `kwinplace: placed the window`** (`flow.go:373`)
   - Nothing in the repo parses it: no hit for `placed the window` outside `flow.go`. `doc.go:76` describes it, and the `NextStarts`, `SameStarts` and `AWindowKWinLeftUntiledLogsNoTile` rows of `TestFlow_PlaceCountsFromTheParentOrchWindow` (`flow_test.go:38-50`) assert it.
   - `docs/overview.md` has no list of kwinplace log lines that would go stale (only line 376 and line 2814 mention the package).
   - The study `docs/research/kwinplace-no-use-followup-7ae50c.md` covers `callDBus` reachability, which this diff doesn't act on, so `PATTERN-research-preamble` doesn't apply. Covered.
4. **Test fake `appliedReport` now sets Output, Zone -1 and Tiled** (`flow_test.go:283-300`)
   - Callers: the harness's default `apply` (`flow_test.go:334`), the new row's override (`flow_test.go:45`), and both recordings tests (`recordings_test.go:185,225`).
   - Those recordings tests assert only `wantApplies`, the orders sent. No production code reads Zone or Tiled from the apply report, so the fake's new values change nothing those tests exercise.
   - The `retile_test.go` overrides at 224/254/277/294 build their own reports. Covered.
5. **Package doc line** (`doc.go:76`)
   - The inserted line now sits between "A window left where it opened therefore says why." and "It then takes the placement lock…". The following "It" now reads as the placement that moved its window, and the order looks reversed: it seems to log the move before taking the lock it applies under. The line was added in the wrong place; see finding 1.
6. **Rules**
   - PATTERN.md has no kwinplace-specific entry.
   - `PATTERN-sole-parsers`: the window line is still parsed only by `ParseApplyReport`. Holds.
   - `PATTERN-code-conventions`: `"not reported"` and `"all"` are log values, not names or paths that go stale. Holds.
   - `PATTERN-file-length`: `flow.go` is 489 lines. Holds.
   - `PATTERN-test-speed`: the new case is a row in an existing tier-0 table. Holds.
   - `PATTERN-config-key-names`: no config key is named. Holds.
   - Stencil wording: no stencil changed. Not applicable.
   - Declared PATTERN changes: none declared. Nothing to land.
   - Commit messages and departures: the one commit (ecfc179) has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: no assertion was dropped or widened, since the old `wantLog` check for unmoved rows moved up and still runs, and the record's Goal asks for added logging, not a bug fix.

**Findings**

1. **LOW**, consistency, `internal/kwinplace/doc.go:76`. The new sentence about the post-move log sits before "It then takes the placement lock, kwinplace.lock beside the script lock. Under that lock it queries, plans, applies and records." The paragraph now says a placement logs where its moved window stands and only then takes the lock it moves the window under. The following "It" also now points at "a placement that moved its window" rather than at every placement. Evidence: `doc.go:72-78`. Fix: move the sentence after "Under that lock it queries, plans, applies and records." (`doc.go:78`).

**Tool calls**
1. grep over repo docs and code outside `internal/kwinplace`, the two pattern files and `query.js`, plus `recordings_test.go:240-275`: my context had no repo-wide consumers of the changed outputs and no body of `EveryRecordingReads`.
2. grep of `kdekit.go`, `docs/overview.md`, the kwinplace research study and the research index: checked whether the test kit or the docs describe the apply window line or the kwinplace log lines.
3. grep of the remaining `docs/*.md` and `PATTERN.md` for kwinplace: checked for a logging inventory or PATTERN entry naming kwinplace.

I created no throwaway repositories.
