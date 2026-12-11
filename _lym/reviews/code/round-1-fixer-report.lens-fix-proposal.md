```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1, F2, F4, F5, F6) through the fix-proposal lens.

Fixed as proposed: F1, F2, F4, F5, F6. The fixer changed F5's wording slightly (a `standsInFor` key) but kept its substance.

**Findings**

1. **MEDIUM** — `busreport.go` `openSessionBusReports`, called from `runner.go` `runLocked` as `r.openReports(ctx, r.callTimeout)`.
   - **Summary:** The F1 bound is `callTimeout`, which is 5s by default and was meant for a single external call.
   - **Evidence:** A session bus that is slow but alive could take longer than 5s for dial, Auth, Hello and Export together, so the report channel is dropped and the run falls back to the journal.
   - **Effect:** On the failing domain-user machine the journal is unreadable, so that fallback ends in `ErrJournalUnreadable`, the exact failure this change exists to fix.
   - **Fault in the proposal:** It reuses a bound whose meaning is "one external call". Dial, Auth, Hello and Export are four sequential steps under one bound. The reviewer's proposal is sound in shape, and this is a judgement on the bound's size.

2. **LOW** — `busreport.go`, the `case <-timer.C` and `case <-ctx.Done()` branches of `openSessionBusReports`.
   - **Summary:** The goroutine-and-select form leaks the dial goroutine and its connection when the bus never answers at all.
   - **Evidence:** The abandoned goroutine closes the connection only if the dial eventually returns. If `Auth` or `Hello` blocks forever, the goroutine and the socket live until process exit.
   - **Effect:** The CLI is short-lived, so this is acceptable. Nothing in the code or its doc comment says so. The comment "A connection that opens after the wait was given up on is closed at once" is silent on a dial that never returns.

3. **LOW** — `runner_test.go`, the `ReportOnTheSessionBusStandsInForAnUnreadableJournal` subtest, which uses `splitBeforeEndLine`.
   - **Summary:** The F2 proposal makes the test rely on an unasserted ordering of the recording.
   - **Evidence:** `splitBeforeEndLine` assumes the query run's end line is the last line of `neve-query/journal.txt` and that no other run's lines follow it. The source notes say run ids `95cc1cd9ad31` and then `3e269ffe3222` were recorded, so the order holds today. A re-recording that changes it would break the helper silently.
   - **Failure mode:** If the marker is missing, `bytes.Index` returns -1 and `report[:end]` panics. That fails loudly, which is acceptable.

4. **LOW** — `runner.go` `runLocked`.
   - **Summary:** The F4 proposal's `errors.Join(ErrScriptTimeout, journalErr)` yields a two-line error message.
   - **Evidence:** `errors.Join` separates its errors with a newline, so the logged and returned error is multi-line.
   - **Effect:** This is cosmetic. The `busErr != nil` guard the fixer added next to it is correct. Without the guard, a timeout joined with `ErrJournalUnreadable` would have printed a `%v` of a nil `busErr`.

**Checked and no breakage found**
- F6: the revert restores the base state of `internal/shedverbs/loopwait_test.go`, and `go vet` passes.
- F5: `recordedReports` now drives the production `reportInbox.Report` and `reportInbox.lines`. `source.yaml` has no strict-key consumer, since a grep of `recordings_test.go` found none.
- F2 and F4: the fixer's red-checks showed the new and changed subtests failing with the covered code broken.

**Tool calls:** none. My context already held every file I needed.

No throwaway repositories created.
