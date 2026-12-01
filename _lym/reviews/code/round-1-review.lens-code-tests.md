```yaml
lens: code-tests
outcome: reported
```

Restating my task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test that would fail if it broke.

**Behaviour → test that pins it**

1. `Store.SetStatus` wraps `ErrTaskNotFound` and keeps its message.
   - The message is pinned by the existing `store_test.go` exact-message checks (:786, :833).
   - The wrap is pinned end to end by `TestParentPush/ALandingOnOriginWhoseEntryWasPrunedIsSettled`: without it, `DoneWrite` errors and the landing stays.
2. The real `DoneWrite` seam treats a missing entry as done → same prune subtest.
3. The real `DoneWrite` seam still returns any other `SetStatusPushed` error → **none**.
   `AFailedDoneWriteHoldsBackNoPushOfALaterLanding` swaps out the whole seam, and no other test drives a real `DoneWrite` failure.
4. A failed `DoneWrite` no longer stops `settleParent` from pushing → `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`. It checks that origin reaches two's tip, two is marked done, and one's landing stays. It would fail on the pre-fix code.
5. `settleParent` returns the unsettled failures as owed after the push → **none that tells it apart**.
   - That subtest's `errors.Is(err, errPassWaits)` also holds if `settleParent` returned nil.
   - With nil, `deps.Push` succeeds, the landing of one keeps `targetAhead` true (`targetreads.go:30`), `before.Landings != after.Landings` sets `onMark` false, and `awaitInterval` hits the fake `Wait` → `errPassWaits` anyway.
   - So the owed return is not pinned. The backoff and the stuck-ledger Warn depend on it.
6. `SettleRefused` records or clears the refusal, then returns the unsettled failures as owed → **none**. No test reaches `SettleRefused` with an unsettled landing.
7. `dropLandedElsewhere` skips a landing whose tip origin holds → `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`. It asserts one's landing still stands, so a drop would fail it.
8. `pushParent` skips an on-origin landing as a push candidate → **none**.
   - In the one subtest with an unsettled on-origin landing, the newer landing two is unblocked and becomes `allowed` either way, so taking the skip out changes nothing.
   - Nothing covers an on-origin unsettled landing that would be the newest allowed tip, the non-fast-forward case the summary names.
9. The `removedFromParent` fold, where a landing not carried by the parent's head is held → the existing `ALandingCommitRemovedFromTheParentIsNotPushed`.
10. `RecordLanding` records nothing when the tip is on origin and the entry is done → `ALandingRecordedAgainAfterItsDoneWriteRecordsNothing`.
11. `RecordLanding` records nothing when the tip is on origin and the entry is gone → `ALandingRecordedAgainAfterItsEntryWasPrunedRecordsNothing`.
12. `RecordLanding` still records when the entry is present but not done:
    - For a tip origin lacks: every `f.land` in `TestParentPush`.
    - For a tip origin holds: `TestFinalizeQueue_LandsABatch/AMemberWhoseRecordsToHoldFailsHoldsItsEntrysRecordsHead`, which the diff edited by adding `q.addRun("other")`. It pins this only indirectly.
13. `RecordLanding` still records when the entry is done but origin lacks the tip → **none**.
14. `RecordLanding` logs and records on a failed board read or a failed origin read → **none**.
15. The `owedStreak` Warn at the third same-cause failure, quiet below that, reset on a new cause or on success → `TestRun_LogsAnOwedCauseThatRepeats`, all four rows.

**Findings**

- **MEDIUM**, design — `internal/runpusher/parentseams.go:239`
  - Summary: no test pins that the real `DoneWrite` seam still surfaces a `SetStatusPushed` error other than `ErrTaskNotFound`. The not-found discriminator's negative side, which the focus asks about, is unpinned: a seam that swallowed every error would pass every test.
  - Evidence: `parentpush_integration_test.go:737-760` replaces `deps.Parent.DoneWrite` whole. No other test hits a real `DoneWrite` error; I grepped the test files.
- **MEDIUM**, design — `internal/runpusher/parent.go:668-670`
  - Summary: the owed return of unsettled failures from `settleParent` is not pinned. `AFailedDoneWriteHoldsBackNoPushOfALaterLanding` asserts only `errors.Is(err, errPassWaits)`, which a nil return also produces. The interval backoff and the Warn that should surface a stuck ledger (Fix bullet 4) depend on that return.
  - Evidence: the test is at `parentpush_integration_test.go:758`. The nil path runs through `run.go:291-300` and `run.go:341-363`, and the landing keeps the target ahead at `targetreads.go:30`.
  - Fix direction: assert that the landing entry's `IntervalS` doubled, or that the pass's owed error is seen, rather than only the wait.
- **MEDIUM**, design — `internal/runpusher/parent.go:559-566`
  - Summary: no test covers the new on-origin skip in `pushParent`. The one subtest with an unsettled on-origin landing passes without it, because landing two is the allowed tip either way. Nothing covers the case where the on-origin landing would be the newest allowed tip, such as a newer landing held back by another machine's owner.
  - Evidence: the candidate loop is at `parent.go:557-593`; the scenario is at `parentpush_integration_test.go:758-770`.
- **LOW**, design — `internal/runpusher/parent.go:689-701`
  - Summary: no test covers the new owed return of `SettleRefused` when a landing stays unsettled.
  - Evidence: the only `SettleRefused` callers in tests are at `parentpush_integration_test.go:217`, :683 and :693, and none of them has an unsettled landing.
- **LOW**, design — `internal/runpusher/parent.go:739-743` and `parentseams.go:60-69`
  - Summary: `RecordLanding`'s fail-open paths have no test, nor does the case where the entry is done but origin lacks the tip. A failed board or origin read should log and record; a done entry with an off-origin tip should record.
  - Evidence: the new `settledAgain` rows (`parentpush_integration_test.go:774-800`) cover only the two cases that record nothing.

Tool calls:
1. `grep targetAhead` and the test callers of `DoneWrite` / `SettleRefused`: my context lacked `targetreads.go`, which decides whether the pass reaches `attemptPush` and so whether `errPassWaits` tells the paths apart. It also lacked which tests exercise a real `DoneWrite` failure or `SettleRefused`.

I created no throwaway repository.
