```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the diff, which adds one markdown report and no code. I checked each figure the report derives against the gate run records already in context.

**Per item, the case run, correct or not**
- **Functions, branches, error paths:** none. The diff adds no code.
- **Tier1 table, runs 1–3** (wall, slot wait, per-package times, 2 657 / 2 088 / 569): checked against `20261130T175817Z`, `175955Z` and `180122Z-tier1-*.json`. Correct.
- **Repeat run without `--no-carry`:** `175827Z-tier1-3959822.json` shows `carried: true` and 0 s. Correct.
- **Tier2 table, runs 4–7** (wall, slot wait 52.2 / 0 / 4.0 / 0, five named packages, "other five under 2 s", 1 678 / 312 / 1 366): checked against `180347Z`, `180511Z`, `180643Z` and `180814Z-tier2-*.json`. Correct.
- **Derived figures:**
  - 6 264 = 3 × 2 088 and 624 = 2 × 312. Correct.
  - "6 to 16 s off `reedengine`" and "up to 13 s off `reedcli`". Correct.
  - "about 18 s more than run 1": 17.7 and 18.9. Correct.
- **Load table, runs 1 and 3–6:** overlaps recomputed from `slots_held` and `end` match. Correct.
- **Load table, run 2:** "tier0 35 s, tier0 3 s" matches, leaving out a 0.3 s overlap. Correct.
- **Load table, run 7, "none":** wrong (F1).
- **"another run beside them for most of their time" (runs 2 and 3):** wrong for run 2 (F2).
- **"13 packages whose tests call `tiergate.Require(t, 2)`":** wrong (F3).
- **"No run beside a measured run failed from it":** checked against the one failure, a finalize tier0 run beside run 4 (`20261130T180230Z-tier0-120042`). Its failing test is `TestCLIForm_EveryCommand` at 0.00 s, which load cannot cause. The claim holds, but the report does not name this failure. That is a description gap, not a wrong result, so I leave it to the handler.
- **`-parallel=12` in tier1 `GOFLAGS`:** `go vet` ignores a test flag it does not know, and `go test` honours it, as `-timeout=20m` already shows. Correct. This is outside the diff.

**Findings**

**F1. MEDIUM, design.** `docs/research/speed/gate-test-parallel-2026-11-30.md:73` and `:75-76`.
- **Defect:** The load table says run 7 had no run beside it, and the text calls runs 1 and 7 the two that had the hub to themselves. In fact a tier1 run of slug `finalize-tier0-merged-scope` held the other slot for all 88.8 s of run 7.
- **Evidence:** That run held the slot from 19:06:44.23 to 19:08:39.94 (`_bolt/.lym/gate/runs/*-tier1-*.json`, `slots_held`/`end`). Run 7 held from 19:06:46.12 to 19:08:14.95 (`20261130T180814Z-tier2-653909.json`).
- **Effect:** The "cleanest single figure" for tier2 without the flag (89 s) was measured beside a full tier1 run.
- **Fix:** Correct the row to "tier1 89 s" and drop run 7 from the "hub to themselves" sentence.

**F2. LOW, design.** `docs/research/speed/gate-test-parallel-2026-11-30.md:77`.
- **Defect:** The report says runs 2 and 3 had "another run beside them for most of their time".
- **Evidence:** Run 2 lasted 82 s (18:58:33.7 to 18:59:55.9). Other runs overlapped it for about 38 s: tier0 34.5 s, 3.3 s and 0.3 s. That is under half, so the statement is false for run 2.
- **Fix:** Reword it, for example "beside another run for about half (run 2) and all (run 3) of their time".

**F3. LOW, design.** `docs/research/speed/gate-test-parallel-2026-11-30.md:29` and `:35`.
- **Defect:** The report describes 13 packages "whose tests call `tiergate.Require(t, 2)`", and says the gate left out `cmd/lym`, `internal/impactset` and `internal/testcover`.
- **Evidence:** Those three hold the call only inside string fixtures (`cmd/lym/tierpurity_test.go:177`, `internal/impactset/tiertests_test.go:20`, `internal/testcover/spawnscan_test.go:114`). They have no tier2 tests, so the tier2 set is the 10 packages that ran. "Left out" misstates why.
- **Fix:** Say tier2 has 10 packages, and that the other three only quote the call in fixtures.

Tool calls: none. The context already held every record and file this check needed.
