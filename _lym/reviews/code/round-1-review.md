---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:20
    summary: The change description still describes the pre-fix refusal, by kind with counts and not by worktree, which the diff's refusal text no longer bears out.
    fix: "In `_lym/landing/summary.md`, rewrite the refusal bullet under `## What changes` (line 20 onward) so it says the refusal names each counted session by its kind and hub, a reservation also by its worktree, running and reserved apart, with the example `...the most an account without one takes: running build in models and reserved build in models/t1` (the form `forecast_test.go` asserts). Rewrite the third `## Design decisions` bullet (line 36 onward), which says the refusal names sessions by kind and not by worktree, to state the shipped choice instead: launches are named by kind and hub because the ledger records no worktree for a launch, reservations by kind, hub and worktree."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The `two-way` door is called on a diff that changes what `claude.pacing.fallback_cap` means: the cap no longer holds below `claude.pacing.fallback_from`."
    fix: "In `_lym/landing/summary.md`, change the `**Door:**` line under `## Merge danger` to `one-way`. Leave `**Blast radius:**` at `accounts`, which covers what the change can break."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/sessionledger.go#activeOn
    summary: "The goal point on idle orchs at `awaiting-input` (leave them out of the count, or count them at their real cost) is built by no change; the change description claims the existing ten-minute `activeSpan` already covers it, and no ruling or added entry settles that claim."
    fix: "Leave the code in place and defer this finding to the run's parent. The parent either rules that the existing `activeSpan` exclusion satisfies the idle-orch goal point, or records its drop. The issue reports that stopping an idle orch did not lower the count, so the claim rests on the writer's word alone."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/forecast.go#hubNameOfAccountDir
    summary: "`hubNameOfAccountDir` inverts `fabriclayout.ClaudeAccountsDir` with three hard-coded `filepath.Dir` steps, so claudeengine keeps a second copy of the hub's directory layout outside fabriclayout."
    fix: "In `internal/fabriclayout/hubpaths.go`, beside `ClaudeAccountsDir`, add an exported `HubOfClaudeAccountsDir(accountDir string) string` that returns the hub path whose `ClaudeAccountsDir` is accountDir (three `filepath.Dir` steps), with a doc comment saying so. It is a pure path function with no I/O, so it fits the leaf package. In `forecast.go`, make `hubNameOfAccountDir` call `hubName(fabriclayout.HubOfClaudeAccountsDir(accountDir))` and drop the comment that restates the layout. claudeengine production code already imports fabriclayout (`machineusage.go`)."
---

### [MEDIUM] Change description describes the refusal as it was before the fix commits

**Location:** `_lym/landing/summary.md:20`, `_lym/landing/summary.md:36`
**Issue:** The summary gives the refusal's example as `running build 2; reserved Darn-Write 1` and says the counted sessions are named by kind and not by worktree.
Commit `7818d719` changed `refusalUntil` (`forecast.go:362-364`) to name each session by kind and hub, and a reservation also by its worktree.
`forecast_test.go` asserts that form.
Both claims in the summary are now false.

### [MEDIUM] Merge danger calls a two-way door on a config meaning change

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** Before this change, `claude.pacing.fallback_cap` held an unrated account at any five-hour use until the reading reset.
Now it holds only at or above `claude.pacing.fallback_from` (`forecast.go#fallbackCapHolds`, `pacing.go` `FallbackCap` doc), so a machine that set the cap now gets a different limit from the same value.
The rubric counts a `two-way` call on a diff that changes what a config setting means as a finding.

### [MEDIUM] Idle-orch goal point is not built and no ruling settles it

**Location:** `internal/shuttleengine/claudeengine/sessionledger.go#activeOn`
**Issue:** The board entry asks to leave idle orchs at `awaiting-input` out of the count, or to count them at their real cost.
No hunk changes how a launch is counted.
The change description argues that `activeSpan` (ten minutes, `sessionledger.go:24`) already drops an idle orch.
The issue's report that stopping an idle orch did not lower the count stays unexplained.
The record has no Added-after-Discussion entry or ruling that accepts the argument, so this needs the parent's ruling.

### [LOW] Hub layout duplicated in claudeengine

**Location:** `internal/shuttleengine/claudeengine/forecast.go#hubNameOfAccountDir`
**Issue:** The function hard-codes that an account directory sits three levels under its hub: the Bolt checkout, `.lym`, then the accounts directory.
That layout belongs to `fabriclayout` (`hubpaths.go:52,98,112`).
A layout change there would leave this inverse silently wrong.
A test in `forecast_test.go` builds its input through `ClaudeAccountsDir`, which would catch that drift.

## Rejected

- `fallbackCapHolds` operator precedence (`!read || A && B`): Go binds `&&` tighter, and the code-correctness lens checked every case: no reading, a reset reading, below the threshold, exactly at `fallback_from`, a threshold of 0, and the `rated` early return. All are correct.
- An existing config without `fallback_from` resolving to 0: `LoadOrTemplate` fills a missing key from the template's 50, so behaviour does not change by accident.
- The forecast test rows whose usage moved from 10 to 60 percent: they still test a live reading above the threshold, so their names hold. The row `AFiveHourReadingNearlyEmptyAfterItsResetLiftsTheCapOfAnAccountWithNoRate` covers a live, unreset reading below the threshold. No check is loosened.
- Truncation in `lym beam status`: `battencli/overviewaccounts.go:47` prints `NextReason` whole.
- The comment in `accountreserve.go` names only the below-threshold lift and not the reset lift. It is incomplete but not false, and `doc.go` and `forecast.go` state both.
