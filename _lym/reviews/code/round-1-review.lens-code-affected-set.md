```yaml
lens: code-affected-set
outcome: reported
```

## Per-change affected set

1. **Row visit records move from scratch to `_lym/kept/gatefix/`** (`lymdirs.KeptGateFixerDirName`, `shedrun.KeptGateFixerDirRel`, `rowVisitDir`, `wiring.go:1014`)
   - Writer of the visit dir: `rowVisitDir` / `loomcli/wiring.go:1014` — covered.
   - Status-commit staging: `loomcli/wiring.go:135` (`KeptDirRel` pathspec when the kept dir holds a file), `landingdeps.go:1091` — covered, no change needed.
   - Preflight dirt exemption: `preflight.go:34` (`KeptDirRel`) — covered.
   - Hand-over path filter: `loomengine/config.go:331` `PathsOutsideRunRecords` (`KeptDir`) — covered.
   - Temp-file exclude: `fabricengine/recordsgit.go:83` (`.tmp-*` under `kept/**`) — covered for state's temp files.
   - Lock out of tracked tree: `rowStore.lockPath` via `lock.TrackedFileLockPath` — covered.
   - Index row's kept list: `landingindexrow.go:91` `keptRecordPaths` — covered.
   - `report landed` extract: `extractedSubtrees` holds `KeptDirRel`, walked recursively — covered.
   - `report landed` listing: `reportengine/landed.go:154-178` `keptRecordsAtTag` — **not covered** (F1).
   - Fixer stencils that bound the fixer's writes: `contracts/stencils/gatefix/gatefix-body-darn.md:20,24`, `gatefix-body-card.md:30` — **not covered** (F2).
   - Rule docs: `PATTERN.md` run-records entry, `pattern/PATTERN-run-records.md`, `lymdirs/dirs.go` `KeptDirName` doc, `shedrun/kept.go` header — covered.
2. **`Record.EndedAt`/`Record.Verdict` + verdict constants + `ParseRecords`** — readers: `reportengine` `FixerTally.add`; tolerant records: `state` read/update in the row store, unknown key in `ParseRecords`; `gatefixer/doc.go` — covered.
3. **`markTerminal(guid, fixerOutcome, verdict)` signature** — callers: `rowgate.go` (`waitThenRun`, `waitReplacingInterrupted`, `wait`), `rowstore_test` — all covered.
4. **`Result.EndedAt`** — producer `Await`; consumers `rowWrap.wait`, `fakeFixer`, `await_test` assertion — covered.
5. **`RecordsFileName` export, `VisitDirName`/`VisitRow`** — users: `rowVisitDir` (now calls `VisitDirName`), `reportengine/fixers.go` — covered.
6. **New verb `lym report fixers`** — `reportcli/cli.go` `Command` doc and `Long`, `reportcli/doc.go` (verb list, `--since` default, JSON keys), `README.md` table, `docs/overview.md` reportcli tree line and module bullet, `reportengine/doc.go`, `seam_enforcement_test` `allowedImports`, `cli_test` flag refusals — covered. `docs/overview.md:333` reportengine tree line — **not covered** (F3).
7. **Commit messages / departures** — no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers; none needed. Declared PATTERN changes: the directive declares none, so nothing to check.

## Findings

**F1 — MEDIUM — consistency — `internal/reportengine/landed.go:154`**
`keptRecordsAtTag` reads the kept directory's files plus one level of subdirectories only. Gate fixer files now sit three levels deep (`_lym/kept/gatefix/<visit>/<entry>/{records.json,report-N.md,reply-N.md}`), so `lym report landed` lists none of the newly archived records, although the index row (`landingindexrow.go:91`) names `_lym/kept/gatefix` as a kept record, and the function's own doc says "Files in its subdirectories are included".
Evidence: `landed.go:156-178` iterates `SubdirsAtRevision(keptDir)` then `FilesInDirAtRevision(keptDir/subdir)` only.
Fix: walk the kept directory recursively (e.g. `TreeEntriesUnderDirAtRevision`, which the extract already uses).

**F2 — MEDIUM — design — `contracts/stencils/gatefix/gatefix-body-darn.md:20` (also `:24`, `gatefix-body-card.md:30`)**
The darn and card fixer bodies tell the fixer "Change source only, never a path under `_lym`", while the shared frame (`gatefix-frame-cold.md:37`) makes its last action writing its reply to `{{.reply_path}}`. That reply path now resolves under `_lym/kept/gatefix/...` (row store's `replyPath` in the visit dir, `wiring.go:1014`). Before this change the reply lived under `.lym/` scratch, so the two rules did not conflict. A fixer that obeys the body rule writes no reply and ends `asking`, losing the reply the gate hands back to the writer. No mechanical guard enforces the `_lym` ban (grep found none), so the outcome rests on how the model reads two contradictory instructions.
Evidence: `gatefix-body-darn.md:20`, `gatefix-frame-cold.md:37`, `rowstore.go:170`, `loomcli/wiring.go:1014`.
Fix: carve out the reply file in both bodies ("…never a path under `_lym` other than your reply file"), or keep the reply/report outside `_lym` and copy them into the kept directory at the end.

**F3 — LOW — consistency — `docs/overview.md:333`**
The `internal/reportengine/` tree line lists the kernel's reports (convergence, timing, cost, raddle, replies) and was not extended with the fixer tally, while the reportcli line above it was.
Evidence: `002-docs.diff:11` (unchanged context line).
Fix: append "and each archived run's row gate fixer tally, read from the kept gate fixer records".

## Tool calls

1. Grep docs/contracts/pattern/package docs for the old `gatefix` location and records names, plus verb-list tests — to find docs naming the moved location, which the manifest lacked.
2. Read `reportengine/doc.go` landed section, `gatefix-frame-cold.md` reply rules, `landingdeps.go:140-150` comment — needed to judge stencil and doc members of the set.
3. Grep `landed.go` for `keptRecordsAtTag` use, gatefix stencils for `_lym`, `overview.md` for fixer mentions — to confirm the listing's depth and the stencil rule.
4. Read `gatefix-body-darn.md:14-30` and plan/discussion bodies, and looked for `LymDirName` guards — to read the exact `_lym` ban.
5. Grep for any permission or guard denying writes under `_lym` — to tell whether F2 is mechanically enforced; none found.

No throwaway repositories created.
