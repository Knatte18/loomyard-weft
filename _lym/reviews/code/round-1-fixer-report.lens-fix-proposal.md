```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F2, F3, F4, F5, F6), looking for cases where a proposal is wrong or breaks something.

Findings carried out as proposed or near it: F2, F3, F4, F5, F6. F1 was left to the parent.

**F6 (LOW). `SettleRefused` in `internal/runpusher/parent.go`, the `!held.standing()` early return.**
- The proposal returns only `clearRecordedGap`'s error when no refusal stands. That drops the owed return for an unsettled landing.
- Case: the pass has no standing refusal, `clearRecordedGap` has nothing to clear, and a done write failed. `SettleRefused` now returns nil. Its caller `settleIfRefused` (`internal/beamcli/dobbydeps.go:363-374`) reads that as settled.
- The review accepted this, since the next pusher tick retries the landing. No test pins either return, and the fixer added none.
- Evidence: the changed `SettleRefused` tail. It rests on the review's own claim that the owed streak logs a repeated cause on the next tick. I did not verify that claim.

**F2 (LOW). `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`, the `IntervalS != 120` assertion.**
- The literal 120 assumes `deps.Timing` is zero, so a base of one minute. That holds only while `pusherDeps` leaves `Timing` at its zero value, and a change to the default base would break the test.
- The fixer's red-check showed it fails with the owed return broken (60s instead of 120s). The assertion discriminates.
- This test still uses the hand-written `DoneWrite` stand-in, which is F1's open `decision`. A ruling that replaces the stand-in must carry the F2 assertion with it.

**F3 (MEDIUM). New subtest `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`.**
- The fixer's red-check run with the skip broken failed this subtest, but its output shows `landings = []`, where the intended end state is one standing landing for `one`.
- So the failure may not come from a refused non-fast-forward push of one's tip. The broken pass may instead have dropped or settled the landing (`dropLandedElsewhere` or the owed-step path). Then the subtest would fail on the empty landings list, not on the unpushed tip the review wanted pinned.
- It still fails, so it is not vacuous. What it pins when it fails is unclear, because the assertion bundles origin tip, done, landings and no refusal.
- Evidence: the red-check output `origin tip = 999bb0c… one done = false, landings = []`.
- To disambiguate, split the assertion, or assert the refusal record alone, which `f.requireRefusal()` does after the combined check.

**F4. `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError`.**
- The proposal is sound: the red-check with the not-found guard bypassed made `DoneWrite` return nil, and the test failed.
- The provocation edits `board.json` directly to add a dangling dependency. Edge case: `failDoneWriteOf` writes without the board's lock or a commit. A real `Load` could someday refuse a dangling dependency, which would make F4's error a load error and not a write refusal. Today the test passes either way.

**F5. The `settledAgain` table row `ALandingOfADoneRunOriginLacksIsRecorded`.**
- The proposal is sound: the red-check with the `OriginHolds` conjunct replaced by `true` failed the row (`landings = []`, want 1).
- The new `wantExplained` field only restates `wantLandings` in prose, so it is padding. It is a style nit, not a defect.

**Fail-open `RecordLanding` row.** The review marked it optional and the fixer skipped it. That is within the proposal.

Throwaway repositories created: none.

Further tool calls: none. My context already held everything the lens needed.
