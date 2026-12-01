```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, which finds the test row that pins each behaviour the diff adds or changes.

**Per behaviour, the test that pins it:**

1. `answerRoute` closed scope names the bug-entry route, below and at the hard cap: `TestBouncer_DecisionEscalation` (bouncer_decision_test.go:300-310, :654-661). Pinned.
2. Recipe `scope_closed` comments: static prose, exempt.
3. `Bouncer.awaitsOperator` with an open BLOCKING entry at the hard cap under FullAutonomy: the new `TestBouncer_AutoAccept` row (bouncer_escalation_test.go:515-517). Pinned.
4. `awaitsOperator` through `recorded.unreadable`, `recorded.liveRed` or an unreadable ledger (`err != nil`): none.
5. No mark below full autonomy or at a level that settles: every `wantCause` row of `TestBouncer_AutoAccept` asserts `awaits_operator` false (bouncer_escalation_test.go:666). Pinned.
6. Reason and notice name the operator's ways forward and drop the accept-only offer; a re-call reads the mark back: bouncer_escalation_test.go:667-676. Pinned.
7. Reason of an awaits-operator round with cause `decision`, where the `recordAnswer` clause joins the operator text: none.
8. An unreadable escalation header on a re-call goes Stuck through `unreadableRecord`: no new row. The existing path reached through `readEscalation` covers the same text, so this is not a gap.
9. `escalationHeader.AwaitsOperator` reads back through `ReadEscalationFacts`: `TestReadEscalationFacts` (escalationfacts_test.go:244-251). Pinned.
10. `loomArbiterSeam.AwaitsOperator` wiring (nil `EscalationFacts`, a recorded decision clearing the mark, `found` false): none. drivewiring_test.go:103-138 covers only `JudgesFirst` and `PendingEscalation`.
11. `decideDrive` sends an AwaitsOperator stop to RelayHandBack: `TestDecideDrive` (driverules_test.go:88). Pinned.
12. `facts()` reads AwaitsOperator only at LevelFull: `TestGoDriver_HandBackClassOfAStop` LevelOn row (stopidentity_test.go:352). Pinned.
13. `facts()` reads a failing AwaitsOperator seam as false: none.
14. `classOf` gives ClassOperatorStep with `settle: operator`: stopidentity_test.go:350. Pinned.
15. `ensureTracked` keeps a recorded operator-step class: none. `TestGoDriver_RestartKeepsARecordedEscalationClass` (stopidentity_test.go:421-441) seeds only ClassReviewEscalation.
16. The arbiter-refusal question in the stop report: `TestGoDriver_Settle` row (drive_test.go:462-466). Pinned. The notice count goes to 2, but no row asserts the second notice's text.
17. stopclass comment and doc.go text: prose, exempt.

**Findings:**

- **MEDIUM, design.** `internal/shedadapters/bouncer.go:awaitsOperator`. The unreadable-input, red-live-gate and unreadable-ledger branches have no test row: removing any of the three conditions fails no test. Evidence: bouncer_escalation_test.go:515-517 is the only `wantAwaitsOperator: true` row, and it uses an open BLOCKING ledger.
- **MEDIUM, design.** `internal/loomcli/drivewiring.go:loomArbiterSeam`. The new `seam.AwaitsOperator` closure has no test. Its nil-`EscalationFacts` guard and its `facts.Decision == ""` gate, which clears the mark once a decision is recorded, are unpinned. Evidence: drivewiring_test.go:103 and :138 exercise only `JudgesFirst` and `PendingEscalation`.
- **LOW, design.** `internal/sheddriver/stopidentity.go:ensureTracked`. Adding ClassOperatorStep to the classes a taken-over stop keeps has no test; dropping it from the case list fails nothing. Evidence: stopidentity_test.go:428 seeds only ClassReviewEscalation.
- **LOW, design.** `internal/sheddriver/drive_test.go` (TestGoDriver_Settle, the arbiter-refusal row). The behaviour is that the question is "sent beside the relayed notice", but only the notice count (2) and the report text are asserted, not the notice that carries the question. Evidence: drive_test.go:462-466; drivehandback.go:63-64 builds the notice.
- **LOW, design.** `internal/shedadapters/bouncer.go:escalationReason`. The awaits-operator branch with cause `decision`, where the `recordAnswer` clause is spliced after the operator text, has no row. Evidence: bouncer.go escalationReason; only the budget-cause row at bouncer_escalation_test.go:515.
- **LOW, design.** `internal/sheddriver/drive.go:facts`. The AwaitsOperator seam error path, which logs and reads false so the arbiter decides, has no row. Evidence: drive.go:1052-1058; stopidentity_test.go:290 always answers `(true, nil)`.

**Tool calls:**
1. grep of the test files for `AwaitsOperator`, the `ensureTracked` restart rows and `loomArbiterSeam` tests, to find which test rows pin the new behaviours, since the manifest held no test files beyond the diff.
2. Read of stopidentity_test.go:415-444, to see which class the restart test seeds.

I created no throwaway repositories.
