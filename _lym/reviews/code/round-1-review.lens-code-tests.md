```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if that behaviour broke.

**Behaviour → pinning test**

1. When a step is handed an arbiter attempt and refuses it, the arbiter's stop stays open and the hand-back keeps its identity, class, key, history index, facts, stamp and an `Awaiting` count of 1.
   - Pinned by `TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation` (stopidentity_test.go:413).
2. The refused-attempt hand-back's stop report quotes the refusal's error.
   - Pinned by the `TestGoDriver` row "a step that refused the arbiter's attempt with a guard refusal hands back quoting its error" (drive_test.go:305), through `wantReportHas` on report 3.
3. `handBackRefusedAttempt` falls back to the refusal's envelope stop when `ReadStatus` errors or finds no status.
   - **None.** Both harnesses always answer "found" after a step.
4. When an attempt is handed and the step fails or its envelope does not decode, the open stop is no longer closed. The hand-back through `handBackFailure` now keeps the arbiter stop's identity, where before it opened a new one.
   - **None.**
5. When an attempt is handed and the step answers busy, or takes the attempt, the stop is closed after the step.
   - Only indirectly covered: the existing arbiter-resume rows (drive_test.go:305, :575) pass through this line, but none asserts the identity the next stop gets.
6. A stop whose facts cannot be read and that reads no class without them takes `unnamed` (`trackUnreadableFacts`), is stamped, and counts 1.
   - Pinned by the `TestGoDriver_HandBackClassOfAStop` row "an awaiting stop whose facts cannot be read is unnamed and counts" (stopidentity_test.go:323).
7. A class already held when facts are unreadable (one read without facts, or a taken-over escalation) stays.
   - Not exercised through the facts-error path. This behaviour predates the diff, so no finding.
8. `haltHandedBack` counts an `Awaiting` entry named by a hand-back of any class a halt counts.
   - Positive case pinned by the `TestCountAtRow` row at stopcount_test.go:119. The empty class is pinned by "a wait by design handed back counts nothing" (:125).
   - The other classes `countsAsHalt` excludes, named on an `Awaiting` entry, are **not pinned**. The pause row at :92 is entryless and never reaches `haltHandedBack`.
9. With an unreadable stop record and no settle record naming the stop, `openFoundStop` opens an identity with an `opened` record.
   - Pinned by the `TestGoDriver_BrokenHaltStores` row at stopidentity_test.go:511 (`halts_at_row: 2`, actions `[opened, hand-back]`).
10. With an unreadable stop record, the found stop takes the identity a settle record names (refused blocked start).
    - Pinned by the `TestGoDriver_BrokenHaltStores` row at stopidentity_test.go:516 (`halt: Build/earlier-1`, `halts_at_row: 1`).
11. `settledStopAt` takes the newest record at the key and skips records with an empty `StopID`.
    - **Not pinned.** The seeded row holds a single record with an ID.
12. When the stop record and the settle records are both unreadable, `openFoundStop` opens no identity.
    - **None.**
13. Board item 3's resumed-open-attempt case with an unreadable stop record.
    - **None.** Only the refused blocked start is tested.
14. The change description says each new test or row fails on the code before the change.
    - Checked by tracing each row through the base code. Row 10 would open a fresh identity and stamp `halts_at_row: 2` with a new halt key. The `TestCountAtRow` row would count 0. The `HandBackClassOfAStop` row would read class "". The refused-attempt test would hand back at an empty key. The claim holds.

**Findings**

- **MEDIUM**, class `design`, at internal/sheddriver/drive.go:385-390 (`handBackRefusedAttempt`). The added fallback that hands back at the refusal's own stop when the status is unreadable or absent has no test row. Evidence: stopidentity_test.go:134-145 and the drive_test.go harness always answer "found" after a step.
- **MEDIUM**, class `design`, at internal/sheddriver/stopidentity.go:177-181 (`openFoundStop`). The path where the settle records are unreadable too, which opens no identity and logs, has no test row. Evidence: `TestGoDriver_BrokenHaltStores` rows at stopidentity_test.go:510-537 seed only a corrupt stop record, never an unreadable settle file.
- **LOW**, class `design`, at internal/sheddriver/drive.go:320-322, 333-335. The new behaviour that a step failure or undecodable envelope after a handed attempt keeps the arbiter stop's identity open has no row asserting the identity of that hand-back. Evidence: no row in stopidentity_test.go or drive_test.go:305 scripts a `Step` error or bad envelope after an attempt.
- **LOW**, class `design`, at internal/sheddriver/stopidentity.go:200-204 (`settledStopAt`). Neither newest-record-wins nor skipping records without a `StopID` is pinned. Evidence: stopidentity_test.go:518-520 seeds one record.
- **LOW**, class `design`, at internal/sheddriver/stopidentity_test.go:516. Board item 3 names "a resumed open attempt" as one of the two double-count cases, and only the refused blocked start has a row.
- **LOW**, class `design`, at internal/sheddriver/stopcount.go:58. The new `countsAsHalt` gate in `haltHandedBack` is pinned only for the empty class. No row puts a `pause`, `stale-build`, `dead-driver` or `driver-not-parked` hand-back on an `Awaiting` entry and expects 0. Evidence: stopcount_test.go:92 is entryless (nil history index).

**Tool calls**

1. grep of `*_test.go` for refused-attempt rows and unreadable cases in drive_test.go: the manifest did not include drive_test.go.
2. Read drive_test.go:110-324: to see the existing refused-attempt row and what it asserts.
3. grep of stopcount_test.go row names and excluded classes: the manifest did not include stopcount_test.go beyond the diff hunk.
