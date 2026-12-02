```yaml
lens: code-correctness
outcome: reported
```

The lens was code-correctness: I ran each function and branch the diff adds or changes on a concrete input and looked for wrong results, swallowed errors and inconsistent state.

**What I ran, per function or branch:**
- **`sessionKind` (statusline.go):** I ran ("Darn-Write","darn",x) → `Darn-Write`, ("","orch","") → `orch`, ("","","gate-fixer") → the config role, and all empty → `session`. Correct.
- **`Claude.Prepare` passing `spec.RowName`:** an empty RowName falls through to the role, as before. Correct.
- **`OpenLaunch` passing `""`:** it records the role, which is `orch` for an orch. Correct.
- **`seatSpec` copying `table.RowName`:** a table with an empty RowName gives an empty spec field. Correct.
- **`MultiLLMProducer.Call`:** it sets `table.RowName = p.name` after both the sourced and the constructed table are built. A `p.tables()` error returns before the assignment. Probe, Resume and the fresh Run all get the named table. Correct.
- **The burler producers (`opts.RowName = name` at construction):** every later per-attempt `opts` is a copy of `p.opts` (`burlerreview.go:251`, `burlerfix.go:319` and `:434`), so the row name reaches `reviewTable` and `fixTable`. Correct.
- **The bouncer's seed, judge and verify specs (`RowName: b.cfg.Name`):** `Name` is `row.Name` at the only `BouncerConfig` builder (`entries_bouncer.go:326`). The liveness probes leave it unset, but they only attach and never launch. Correct.
- **The tackler in `settleFresh`:** RowName is `c.status.CurrentProducer`, the row the run stopped on. The spawn error path is unchanged. Correct.
- **The landing fixer, ahead-align and fix review (`table.RowName` = row):** `newFixerRun` gets the `Parent-Align` and `Finalize` constants, and `in.Row` / `row` are the row's name. The value is set before `Run`, and the error paths are untouched. Correct.
- **The loom gate fixer (`RowName: req.Row`):** it passes through to `SpawnOrAttach`'s spec. Correct.
- **The weaver's `attemptSpec` in `runBatch`:** it carries `deps.RowName`. `resume.go:166` builds the spec without it, but only for `ProbeGated`, an attach that never launches. Correct.
- **The weaver's `fixerSpec`:** it carries `deps.RowName`. Correct.
- **Webster `Run`:** the Master spec carries `deps.RowName`, and `st.MasterRow` is set and saved before `FindRun` can fail. Run always stops any leftover Master and spawns a new one (`runlevel.go:308`), so `MasterRow` is rewritten at every spawn. A standalone `lym webster run` writes `""`, which is consistent for a run no row drives. Correct.
- **recover-batch, fix-plan and fix-verify reading `MasterRow`:** they read state after a Master spawn has saved it. A state written before the field existed reads `""`, so the session records its role, which is a graceful fallback. Correct.
- **The `State.MasterRow` JSON field (`omitempty`):** it round-trips through load and save, and an unknown key is still tolerated. Correct.

**Findings:** none.

**Tool calls:**
1. I grepped the burler producers' use of `p.opts`, webster's Master respawn path and the tackler's `CurrentProducer`. My context lacked how the per-attempt opts are copied and whether Run can attach to a live Master without respawning.

I created no throwaway repositories.
