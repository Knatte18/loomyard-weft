```yaml
lens: code-correctness
outcome: reported
```

**Function / branch list (case run → result)**

- `Await` (await.go:111-116): terminal on first poll → `EndedAt` = the poll's `now`, `ElapsedS` from the same `now` — correct. Running at the deadline → `EndedAt` zero — correct.
- `rowWrap.wait`, Await error: Stop fails → joined error, record stays live — correct. Stop succeeds → marked died with zero end, so `EndedAt` kept (empty), verdict "" (rewritten by the caller's later `markTerminal`) — correct; the missing end time is documented in record.go.
- `rowWrap.wait`, terminal result → `endedAt` carried through — correct.
- `waitReplacingInterrupted`: interrupted with replace → marked with "" verdict and end time; replacement spawn fails → returns the same rec, `waitThenRun` re-marks it with the verdict, keeping its end — correct. Over budget → same re-mark — correct.
- `waitThenRun`: Passed with markOnPass → `VerdictPassed`; Pending → `VerdictPending`; Terminal → `VerdictTerminal`; failing/WriterOnly → `VerdictHandedBack`; inner error → record stays live, no verdict — correct. Interrupted without replace → record stays live, no end, no verdict (see finding 4). Non-fixer entry failing over a live record → marked handed-back — correct.
- `verdictOf`: zero `GateResult` → handed-back — correct.
- `markTerminal`: zero `endedAt` → keeps prior end; non-zero → UTC RFC 3339; verdict "" clears an earlier verdict (every caller passes "" only before the final mark) — correct. Missing guid → error — correct.
- `rowStore.lockPath`: path under `_lym` → lock under the checkout's locks dir, outside the tree; no `_lym` ancestor → path+".lock". Missing lock dir on read: `ReadJSON` tolerates `ErrNotExist`; the write path `mkdirParents` the lock dir — correct.
- `VisitDirName`/`VisitRow`: `Darn-Write-3-1` → Darn-Write; `3-0`, `-3-0`, `Darn-Write--0`, `x` counters → false. A row name with a numeric last segment (none exist) would mis-split — correct for real rows.
- `ParseRecords`: `null` → nil slice, no error, adds nothing; `{}` → error → finding; unknown key → accepted — correct.
- `ComputeFixers`: tag before `since` → skipped; unnamed tag → finding, not counted in `Selection.Runs`; tag with no `kept/gatefix` → `SubdirsAtRevision`→`dirTreeAtRevision` returns nil, nil, so no rows and no error — correct. Real read error → aborts the whole report, as documented.
- `readRunFixers`: entry dir without `records.json` → `ErrPathNotAtRevision`, skipped; undecodable → finding; bad visit name → finding — correct.
- `FixerTally.add`: status "" → Running; unknown status from a newer binary → Running (minor miscount); dead "asking" → Dead only; `endedAt` before spawn or missing → untimed — correct. Verdict pending/terminal → counted nowhere (finding 3).
- `FixerTally.merge`: every field summed — correct.
- `RenderFixerMarkdown`: empty report → empty tables; the "with a fixer" figure is wrong (finding 2).
- `fixersCommand`: `parseCostOptions` validates `--since`/`--format`, default seven-day window — correct.
- `rowVisitDir` (new root), `keptRecordPaths` (`os.Stat`, skips when absent) — correct.
- Upgrade across the move, with a live record at the old scratch location — not read and no failure (finding 1).

**Findings**

1. MEDIUM · design · `internal/loomcli/wiring.go:1014` — A fixer left live by an older binary is orphaned after the upgrade. The visit directory now resolves only under `_lym/kept/gatefix`, so a live record in `.lym/shed/<run>/gatefix/...` is neither waited on nor reported expired. On a driver restart across the upgrade, the wrap spawns a fresh fixer (with a fresh budget) while the old strand may still be editing the tree, and the old record is never terminal-marked or archived. The focus asked whether an old record "is still read or fails cleanly"; it does neither. Evidence: `rowgate.go:194-204` (`liveRecord` reads only `openStore`), `rowgate.go:349-356` (`expired`), `loomcli/gatefixer.go` `rowVisitDir` (diff 004 lines 37-47).
2. LOW · design · `internal/reportengine/fixersmarkdown.go:31` — "with a fixer: %d" prints `len(report.Runs)`, which counts one entry per run and row, not runs; a run with Darn-Write and Plan-Write fixers counts twice. The test world has exactly this case: the `fixed` tag gives 2 entries for 1 run (`fixers_test.go:309-316`).
3. LOW · design · `internal/reportengine/fixers.go:219-224` (`FixerTally.add` verdict switch) — `VerdictPending` and `VerdictTerminal` are counted nowhere, so a fixer after which the gate ended the run is invisible in the report, and Passed+HandedBack silently falls short of ended episodes. The record stores the terminal verdict (`record.go` diff 003 lines 71-81) but the tally drops it.
4. LOW · design · `internal/gatefixer/rowgate.go:257-260` with `await.go:111-116` — An interrupted fixer that a non-fixer entry leaves live keeps no end time. When the named entry later re-waits it, `Await` classifies the gone strand again and stamps `EndedAt` with that later poll's time, not when the fixer ended, so spawn-to-end time is overstated by the gap. If the run is archived in between, the episode counts as Running.

Tool calls:
1. `gitrepo.SubdirsAtRevision` and the fake's — to learn how a tag with no `kept/gatefix` dir behaves; the manifest lacked gitrepo.
2. `state` MkdirAll / `keptRecordPaths` body — to learn whether the lock dir outside the tree is created and whether the new candidate is existence-checked.
3. `state.mkdirParents` and `dirTreeAtRevision` — to confirm the missing-dir return is nil,nil and that the lock parent is created on write.
4. `state.ReadJSON` / lock acquire — to confirm a read before any write tolerates a missing lock dir.

No throwaway repositories created.
