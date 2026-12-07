---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/pyt-septim-farm-trial.md:46
    summary: The report says the pytest counts the farm read back were lost with the torn-down worktree, but the pyt hub keeps them in its gate run records, so the counts the board entry's Work asks for are missing on a false premise.
    fix: "In docs/research/pyt-septim-farm-trial.md, replace the `## Pytest counts` section (lines 46-52) with the counts from the pyt hub's gate run records under /home/knatte/Code/lym-python-LYMHUB/_bolt/.lym/gate/runs/, each a tier0 run with host septim and failed 0, skipped 0: 20261207T155648Z-tier0-2228730 (scope_form computed) discovered 76 passed 76; 20261207T155818Z-tier0-2257426 (scope_form targets) discovered 64 passed 64; 20261207T155909Z-tier0-2273529 (scope_form computed) discovered 76 passed 76; 20261207T160025Z-tier0-2298293 (scope_form all) discovered 76 passed 76. Each run's .log shows pytest's own `76 passed` (or `64 passed`) line and a JUnit file under /srv/lf/<dir>/tmp/junit.xml, read on the farm with the interpreter /var/lib/lymfarm-toolchains/lymfarm-python/3.12.16+uv0.13.9/bin/python3. Add the counts to the Result table as a column, matching the targets run to the `tiers 0 targets` row and the computed, computed and all runs to darn-write, code-burler-fix and finalize in time order; that match by order is unverified, since the .json records hold no call name, and the archived verify logs under _bolt/.lym/log-archive/tally-average-word-length/20261207T160221Z/verify/ (verify-1 to verify-3, holding the 155648Z, 155909Z and 160025Z runs) support it. Drop the sentences that the counts were not recovered and the advice on keeping them in a repeat. Then change the same claim in docs/research/README.md:253, the index entry's `and the pytest counts were not recovered`, to the counts (76 of 76 on each full run, 64 of 64 on the targets run), and in _lym/landing/summary.md replace the `pytest counts ... were not recovered` design-decision bullet with the counts and their source."
  - id: F2
    severity: NIT
    class: consistency
    location: docs/research/pyt-septim-farm-trial.md:43
    summary: The listener's times 16:52:15 and 16:52:20 carry no time zone, so a reader cannot set them against the run, which pyt's run records log in UTC as 15:55 to 16:00.
    fix: "In docs/research/pyt-septim-farm-trial.md:43-44, state the zone of the listener's times, which are Neve's local time (UTC+01:00), e.g. `at 16:52:15 Neve time (UTC+01:00)`, or give them in UTC as 15:52:15 and 15:52:20."
---

### [BLOCKING] Pytest counts are reported lost but survive in the hub's gate run records

**Location:** `docs/research/pyt-septim-farm-trial.md:46`

**Issue:** The board entry's Work asks the final report to name "the pytest counts the farm read back".
The report says they "were not recovered", because `lym gate report` gives no test counts and the task's worktree holding the traces "was torn down at landing before they were read".
The worktree's loss is not where the counts live.
The pyt hub's `_bolt/.lym/gate/runs/` holds one `.json` record and one `.log` per tier run of the task, all four with `"host": "septim"`, `"slug": "tally-average-word-length"`, and `discovered`, `passed`, `failed` and `skipped` fields: 76/76, 64/64, 76/76 and 76/76, none failed or skipped.
The `.log` files carry pytest's own summary line and the JUnit path on the farm (`/srv/lf/<dir>/tmp/junit.xml`), so they are the counts the farm read back.
The hub's log archive for the task, `_bolt/.lym/log-archive/tally-average-word-length/20261207T160221Z/verify/`, repeats the three verify runs with the gate's `host farm:septim ... discovered 76 passed 76 failed 0 skipped 0` line.
The report's claim, its closing advice for a repeat, the README index entry's `the pytest counts were not recovered` and the change description's matching bullet all rest on that premise.
The same records also confirm every other claim of the Result section: four tier0 runs, every one on Septim, none on Neve, the interpreter `3.12.16+uv0.13.9` from the farm's toolchain store, and the landing as `03df02b`.

### [NIT] The listener's times give no time zone

**Location:** `docs/research/pyt-septim-farm-trial.md:43`

**Issue:** "at 16:52:15" and "at 16:52:20" are Neve's local time; pyt's run records (`status.json` of the run) and gate records stamp the run in UTC, from 15:55:31 to 16:00:48.
Read against those, a provisioning at 16:52 would fall after the run, which it did not.

## Notes on the focus questions

- Farm host per gate call: borne out; the four `.json` gate records each name `septim`, and pyt:orch's final report on creel (ly journal, id 6702) matches the table.
- uv-python toolchain: borne out by the same creel report and by the interpreter path in every run log.
- Tiers 1 and 2: the report states the gap; pyt's `_bolt/_lym/config/gate.yaml` declares only `tier0`, so the account holds.
- Exactly one run: pyt's weft shows one run, `tally-average-word-length`, on 2026-12-07; the report names only that run.
- "No `lym` fault" against the pairing gap: pyt:orch's release mail (creel id 6663) calls the missing `.venv` "a setup gap, not a lym fault", and the report keeps it apart as a pairing gap filed as `farm-pair-venv-warning`, which the ly board holds in the `python` project, as the Work asks; no finding.
- No stop, halt or chase: the batten history's one `stuck` Run-Shed outcome is its routine child-done poll, also seen on earlier runs of the hub; no finding.
- README rules: the preamble's fields and values follow `PATTERN-research-preamble`, `commit: unknown` included, since the named sources do not give the binary's commit; the title, the entry's `- [name](path) — ...` shape, its `Outcome: open; ...` line and its place under `## gate` match the section's other recent entries.
- Names of the tooling: the report and the change description name lym, its gate, tiers, a darn task and a board slug, but this repository is lym and its research index studies lym's own runs, so those names are its own subject; no finding.
- Merge danger: `two-way` and `docs` fit a change that adds one report and one index line.
