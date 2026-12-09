```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G0:** the orchs' account keeps headroom for them, so task sessions must not use it up.
- **G1:** an `auto` pick for a task session refuses an account an orch runs on once its seven-day window passes a reserve threshold. The threshold is a `claude.pacing` key, 85 by default. The session then takes another account, and falls back to the orch's account only when no other account admits it.
- **G2:** orch sessions themselves are never held by the reserve.
- **G3:** `lym claude account show` names the reserve on the account it applies to.
- **G4:** a test shows a task session on `auto` taking B when A, the orch's account, is past the threshold and ranks first.

**Changes and what they trace to**
- **C1:** `holdOrchReserve` and `pickCandidate.weekUsed` (`pickorder.go:134`, `pickorder.go:200-225`) traces to G1 and G0. The comparison is strict `&gt;`, which matches "passes". The fallback when nothing else admits is the early return at `pickorder.go:214`.
- **C2:** the `claude.pacing.orch_reserve` key traces to G1. That covers `PacingConfig.OrchReserve`, `pacingSettings.orchReserve`, the `resolvePacing` range check (`pacing.go:21,41-44,64,84-86`), the template default 85 (`template.yaml:25`) and the `config_test.go` rows.
- **C3:** the `Orch` mark on `accountRow`, `accountFile.orchAccounts` and the mark set in `decideRow` (`accountrow.go:31-44,209`) are forced by G1. The pick needs to know which accounts the orchs run on, and the entry names no source.
- **C4:** `orchReserveAccounts`, which holds nothing outside a task worktree (`accountrow.go:49-54`), traces to G2.
- **C5:** the hold is wired into every task pick path, which traces to G1:
  - `resolveSetting` and `pickRow` (`accountrow.go:204,224,234,273-281`);
  - `admitAndReserve`, which covers both `ReserveAccount` and `ReserveLaunchRoom` (`accountreserve.go:90-97`);
  - `SwitchAccount` (`accountswitch.go:92-93`).

  Each of these orders candidates as the `auto` pick for a task's session, so each falls under "an auto pick for a task session".
- **C6:** the `orch reserve:` line in `ShowAccounts` (`accountverbs.go:230-233`) traces to G3. Applying the hold to the show's "a fresh auto session gets" line in a task worktree (`accountverbs.go:237-239`) is forced by G1, since that line reports the `auto` pick, which G1 changes.
- **C7:** the doc updates are forced by C1, C2, C3 and C6. They are `docs/overview.md`, `docs/reference/claude-accounts.md`, `doc.go` and the doc comments on the changed functions.
- **C8:** the tests trace as follows:
  - The `accountrow_test.go` row `ATaskOnAutoPassesOverTheOrchsAccountPastItsReserve` traces to G4. A is at 94% and resets in an hour, so it ranks first. B is at 90%, and the task takes B.
  - The row `AnOrchOnAutoTakesItsAccountPastTheReserveAndMarksItsRow` traces to G2 and C3.
  - Adding `Orch: true` to the existing prime and beam rows, and the `others` harness field, are forced by C3.
  - The `accountreserve_test.go` subtest traces to G1, covering both the hold and the fallback.
  - The `accountverbs_test.go` subtest traces to G3 and C6.
  - The `config_test.go` row and the template expectation trace to C2.

**Decisions and the changes that build them**
- G0: C1–C5
- G1: C1, C2, C3, C5
- G2: C4, plus the orch row in C8
- G3: C6
- G4: the first `accountrow_test.go` row in C8

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. There are no `Pattern-Departure:` trailers to judge, since the one commit carries none.

Tool calls: none; the inherited context held everything this lens needed. No throwaway repository was created.
