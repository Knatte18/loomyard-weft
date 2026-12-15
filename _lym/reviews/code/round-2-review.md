---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: LOW
    class: decision
    location: internal/shuttleengine/claudeengine/forecast.go#orchWeekRate
    summary: The forecast counts the orch sessions of every hub on the account, not only the hub's orchs the Goal names; the parent and the arbiter ruled to accept it, but no added entry settles the held finding
    fix: "Leave the code in place and defer to the run's parent. Two choices: accept the machine-wide count, as the parent's ruling of 2026-12-15 on F4 already does (\"Accept the machine-wide count: every orch session on the account draws on the same seven-day window, whichever hub it serves, so counting them all is the right reserve, and it only enlarges the reserve within the key's bound.\"), or file a board note for a follow-up that records the hub in each sample's active launches so the forecast can filter by hub. The ruling's premise holds in the code: orchReserveLimit returns max(pacing.orchReserve, usageLimitPercentage-need), so the limit never falls under the key."
prior:
  - id: F1
    status: resolved
    answer: orchWeekRate now counts a launch through agentname.MatchesRole(launch.Kind, agentname.RoleOrch), the matcher the other orch checks use, and the ANumberedOrchStrandCountsAsAnOrch row (used 86, not held) fails under the exact comparison, which gives no rate and falls back to the key's 85.
  - id: F2
    status: resolved
    answer: The change description's Merge danger section now reads one-way, which agrees with the diff changing what claude.pacing.orch_reserve means.
  - id: F3
    status: resolved
    answer: The wall time starts at the earlier sample of the first pair that counts an orch, the doc comment says so, and the HoursBeforeTheFirstOrchPairDoNotDiluteTheRate row holds at 99 only with the 10-hour span (limit 98), not the 20-hour one (limit 99).
  - id: F4
    status: open
  - id: F5
    status: resolved
    answer: ShowAccounts renders the rate with strconv.FormatFloat(forecast.orchWeekRate, 'g', 2, 64).
---

### [LOW] The orch forecast counts every hub's orchs on the account

**Location:** `internal/shuttleengine/claudeengine/forecast.go#orchWeekRate`

**Issue:** Carried from F4, held by the parent.
A sample's active launches name a kind and a model, not a hub, so `orchWeekRate` counts the orch sessions of every hub on the account.
The parent and the arbiter both ruled to accept this, and the code bears out the ruling's premise:
the limit is `max(orchReserve, 100 - need)`, so a larger count only enlarges the reserve within the key's bound.
No added entry settles the held finding, so it stays open for the parent.

## Focus verdicts

- Numbered orch strands: `orchWeekRate` uses `agentname.MatchesRole(launch.Kind, agentname.RoleOrch)`, which matches `orch` and `orch-N` for N ≥ 2, the same matcher `scope.go`, `usersetup.go` and the creel and beam checks use.
  The row `ANumberedOrchStrandCountsAsAnOrch` covers it, and the row would fail without the matcher: a missing rate falls back to the key, holding at 86.
- Wall-time start: the denominator runs from `orchsFirstRan`, the earlier sample of the first pair the loop does not skip, to now.
  The doc comment states this start, and hours before it do not dilute the rate.
  `minimum_active_time` is refused unless positive, so a rated result always has a set `orchsFirstRan` before now, with no division by zero.
  The row `HoursBeforeTheFirstOrchPairDoNotDiluteTheRate` distinguishes the two starts.
- Merge danger: the door reads `one-way`, which agrees with the diff changing what `claude.pacing.orch_reserve` means.
  The blast radius `claudeengine` covers the account pick, reservation, usage-limit switch and account display the diff changes, all inside that package.

## Rejected

- The change description's Tests section lists seven of the table's nine rows; it leaves out the numbered-orch and first-orch-pair rows.
  That is an incomplete list rather than a false claim, and an incremental round raises only BLOCKING findings.
