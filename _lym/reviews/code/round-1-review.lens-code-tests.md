```yaml
lens: code-tests
outcome: reported
```

**Critical behaviours → test that pins each:**
- Endpoint reader takes `utilization` on the 0–100 scale and `resets_at` RFC 3339, drops a null window — `TestParseUsageAnswer_RecordedAnswers` (selfreading_test.go:504), literal expected values (23, 41, 72, literal reset seconds), over every recording, with a guard that fails when a recording joins without a row. `five-hour-not-started.json` is the live recording, so the scale and null case are pinned from a real answer.
- A stale reading is taken afresh and merged into the machine-wide record, keeping `SelfReadAt` — `TestClaude_SelfTakenReading` row `AReservationTakesAStaleReadingAfresh` (selfreading_test.go:638), `taken` want holds both windows and `SelfReadAt: now`, literals.
- The judgment path (`judgeAccounts`) refreshes too — row `AnAdmissionTakesAStaleReadingAfresh` (selfreading_test.go:639).
- Try is marked before the request, so a failed request still holds off other hubs for the span — row `AnUnreachableEndpointLeavesTheReadingAndMarksTheTry` (selfreading_test.go:644) wants `triedNow`.
- No request within the span after a try or a fresh reading — rows `AReadingTriedWithinTheSpanSendsNoRequest`, `AFreshReadingSendsNoRequest` (selfreading_test.go:640-641).
- No token / expiring token sends nothing and marks no try — rows `ATokenAboutToExpire…`, `ALoginWithNoToken…` (selfreading_test.go:642-643).
- Stored `BlockedUntil` survives the endpoint write — `BlockedUntilSurvivesAMerge` in accountstore_test.go:43 via the shared `mergeUsage`.
- Status-line refactor keeps its bounds — `TestClaude_RecordStatusLine` rows `APercentageOf101IsDroppedAndTheOtherWindowWritten` and `AResetEightDaysAheadIsDroppedAndTheOtherWindowWritten` (accountverbs_test.go:86, 91) pin the percentage bound and the reset-ahead bound through `readWindow`. (The five-hour reset-ahead bound has no own row; a single case, no finding.)
- Contract with the real endpoint — `TestUsageEndpoint_Contract` (tier3, by hand) compares each window's read fields with the recordings, as PATTERN-test-stand-ins asks.

**Redundancy / narrowness:** none. The reader test over recordings is the tier0 run over every recording PATTERN-test-stand-ins requires; the self-reading test drives public verbs; they cover different behaviours. All judgment cases are rows in one table test; no expected value is computed by the code under test.

**Findings:** none.

Tool calls:
1. Grep of accountverbs_test.go for `parseStatusLine` / test functions — to find which test reaches the refactored status-line bounds; my context had no test of that path.
2. Read of `TestClaude_RecordStatusLine` rows — to confirm the percentage and reset-ahead rows exist.

No throwaway repositories created.
