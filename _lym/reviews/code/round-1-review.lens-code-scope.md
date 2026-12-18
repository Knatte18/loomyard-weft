```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the board entry and each goal point back to the diff.

**Goal points.** The decision record has no `Added after Discussion` entries and no Decisions.
- G1: when the windows are near empty, admit sessions on the room left, and do not hold them only because no rate is measured.
- G2: leave idle orchs waiting for input out of the count, or count them at their real cost.
- G3: name the counted sessions in `lym beam status`, beside the count.

**Changes, each mapped to its goal point:**
- **C1. The fallback cap lifts below a five-hour threshold. Traces to G1.**
  - `fallbackCapHolds` replaces `fiveHourResetSinceRead` (forecast.go:230-242) and is called from `refusalUntil`.
  - New key `claude.pacing.fallback_from`: `pacingFallbackFromKey`, `PacingConfig.FallbackFrom`, `pacingSettings.fallbackFrom`, and its check in `resolvePacing` (pacing.go:25, 50-60, 76, 86, 100-102).
  - The template default `fallback_from: 50` (template.yaml:29).
- **C2. The refusal names the counted sessions by kind, running and reserved apart. Traces to G3.** This is forecast.go:340-342. It reuses the existing `kindCounts` and `kindCountsText`.
- **C3. Text forced by C1 and C2.** The doc comments in accountreserve.go:24-25, doc.go:184-188, forecast.go:301-307 and pacing.go:156-163, the template's `fallback_cap` comment, and docs/reference/claude-accounts.md:181-187, 262-263. The docs/overview.md:614-615 key list is forced by the new key.
- **C4. Tests forced by C1 and C2.**
  - The config_test.go:83 fixture gains `FallbackFrom: 50`.
  - forecast_test.go: the 10→60 % rows keep the old cap behaviour above the threshold, and the refusal row now asserts the named counts.
  - forecast_test.go adds new rows: an account with no reading plus a reservation, a 1 % reading lifting the cap, and exactly 50 % keeping it.
- Every change traces to a goal point or is forced by one. Unrequested scope: none.

**Goal points, each mapped to the changes that build it:**
- G1: built by C1, with C3 and C4.
- G2: no change builds it. The change description says existing code already satisfies it, and the code I read bears that out.
  - `activeLaunches` counts a launch only while `now.Sub(entry.LastActivity) <= activeSpan`, which is 10 minutes (sessionledger.go:24, 185).
  - `LastActivity` is the modification time of the activity stamp, which only PostToolUse, PreCompact and PostCompact hooks touch. Without a stamp it is the transcript's modification time (sessionledger.go:221-243, settings.go:517-521, 589-591).
  - So an orch idle at `awaiting-input` drops out of the count within 10 minutes of its last tool call. That matches the issue's report that stopping an idle orch did not lower the count.
  - Not a defect. No test pins the idle drop-out, but that is outside this lens.
- G3: built in part by C2. See finding 1.
  - The refusal reaches `lym beam status` untruncated: `nextAutoPick`'s reason goes to `overview.NextReason` (accountverbs.go:328-332), and `AccountLines` appends it whole (battencli/overviewaccounts.go:46-47), which `beamcli/status.go:149` renders.

**Findings**

1. **MEDIUM · scope · internal/shuttleengine/claudeengine/forecast.go:340-342.** G3 is only partly built: the refusal names the counted sessions by kind and count, such as `running build 2; reserved none`, but not which sessions they are.
   - The issue states the purpose as "Nothing names the sessions counted, so the operator cannot see what to close."
   - A count such as `orch 3` spread across hubs still does not tell the operator which session to close.
   - The records hold what would identify them: `ledgerEntry` has a `Hub` field (sessionledger.go:57-60), and `reservation` has `Hub` and `Worktree` (forecast.go:46-49).
   - The change description justifies kind-only naming by how the forecast keys launches. That justification does not meet the ask.
   - Evidence: _lym/discussion/decision-record.md:26-29, 35; forecast.go:340-342; sessionledger.go:55-69.
   - Fix: name each counted session by hub, plus worktree for a reservation, beside its kind. Alternatively, the parent rules that kind counts satisfy G3.

Tool calls:
1. grep for `NextReason` and for tests of the idle drop-out, because the manifest lacked where the refusal reaches the overview.
2. accountverbs.go:310-335, to confirm the refusal reaches `NextReason` untruncated.

I created no throwaway repositories.
