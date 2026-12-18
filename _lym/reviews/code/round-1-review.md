---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: docs/research/trial-step3-rer-1b9c97-decisions.md:85
    summary: The load table gives no figure for the calls the trial is about (tented starts, cs drift capture, lyt tier0, cs verify runs, commits and landings); those rows only say the load lay between two readings, and the report never lists the missing during-call load as not shown.
    fix: "In docs/research/trial-step3-rer-1b9c97-decisions.md, change the two rows that read `between the ... readings` (the 21:09:01 to 21:09:45 row and the 21:10:15 to 21:13:07 row) so each names its bracketing readings with their values, e.g. `not read; 5.27, 8.19, 12.12 at 21:08:40 and 5.42, 7.58, 11.58 at 21:10:00`, and `not read; 6.09, 7.64, 11.56 at 21:10:14 and 2.28, 6.44, 10.32 at 21:14:26`. Add a bullet under `## Not run or not shown`: `The load during the tented starts, the cs drift capture, lyt's tier0, cs's verify runs and the commits and landings: no reading was taken during them, and sar's next sample after 21:10:00 is at 21:20:00.` The sar fact rests on `sar -q` for 2026-12-18, whose samples are ten minutes apart (it labels them in local time, one hour ahead of UTC, so its 22:10 row is the report's 21:10:00 sample)."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/README.md:416
    summary: The index entry promises the refusal on cs while the report's outcome says no tented start was refused; what was refused on cs is vstest's loopback bind, not a start.
    fix: "In docs/research/README.md, in the trial-step3-rer-1b9c97-decisions entry's description line, replace the words `the refusal on` (before the code span naming cs) with `the loopback bind refused on`. In docs/research/trial-step3-rer-1b9c97-decisions.md, rename the summary table's `refusal text` column header to `error text`."
---

### [MEDIUM] Load during the trial's main calls is not given and not listed as not shown

**Location:** `docs/research/trial-step3-rer-1b9c97-decisions.md:85`

**Issue:** The board entry's Report section asks for the load during each call.
The `## Load` table gives readings at 21:08:28, 21:08:36, 21:08:40, 21:10:00, 21:10:14, 21:14:26, 21:14:48 and 21:15:25,
but the two rows covering the tented starts, the `cs` drift capture, `lyt`'s tier0 run, the six `cs` verify runs and the `sbone` and `lyt` commits and landings read only `between the 21:08:40 and 21:10:00 readings` and `between the 21:10:14 and 21:14:26 readings`.
Those are the calls this trial exists to observe.
The figure cannot be recovered now: `sar -q` holds no sample between 21:10 and 21:20 UTC.
The report should therefore say plainly that the during-call load was not read, in its `## Not run or not shown` list, as it does for every other gap.

### [LOW] Index entry calls the cs failure a refusal while the report says no start was refused

**Location:** `docs/research/README.md:416`

**Issue:** The new index entry reads "the refusal on `cs`", and the report's table heads its cs column `refusal text`,
while the report's outcome and opening paragraph say no tented start was refused.
The board entry's step 4 uses "refusal" for a refused tented start, so a reader of the index can take the cs result for the start refusal the first rerun met.

## Checked and not raised

- Step 1: the Setup states the installed `lym` was built from `42084e2a7` with a clean tree; `42084e2a7` is the probe fix the entry names.
- Steps 2 to 4: tenting on in all three at 21:08, one task and one run per hub, no repeats; no tented start refused, so step 4's stop did not apply, and cs's tenting was turned off after its red run.
  The hubs' `_bolt/_lym/config/shuttle.yaml` now read `tenting: false` on `cs` and `tenting: true` on `sbone` and `lyt`, as the report says.
- Landings: `4712a75 Add Welcome to greet.go` tops `sbone`'s code repository, `e0e494b Add Praise to services/api` tops `lyt`'s, and `e27ee87 Add Quantity.IsNegative` is the cs run's commit.
- The policy facts the report quotes, `network.local_tcp: deny` and `session_bytes: 16384`, are in `internal/tenting/agentpolicy/grants.yaml`.
- The 21:10:00 sar reading, 5.42, 7.58, 11.58, matches `sar -q`'s sample (shown as 22.10 in local time).
- The two filed follow-ups exist on the board as `tent-local-tcp-blocks-vstest` and `tent-session-bytes-overrun`.
- Preambles: the new report opens at `status: open` and its index outcome opens with `open`;
  the earlier report moves to `acted-on`, its outcome and index entry open with no status word, and its body is unchanged, as `PATTERN-research-preamble` requires.
- Edits to the earlier report, the README and `area-trial-sandboxes-round-3.md` only add pointers to the new study; no earlier finding is rewritten.
- The method follows the earlier report's: summary table, Setup, one section per hub, findings that ask for a decision, and not run or not shown.
- The change description's claims match the diff, and its `two-way` door and `docs` blast radius fit a docs-only change.
