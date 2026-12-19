```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the 39 cards. For each guard or branch a card adds or moves, I checked whether its state can occur and whether the site recurs unguarded.

**BLOCKING — card 15 (shedengine-hub-flows): five takeover rows cannot reach their state on one shared hub.**
Five of the eight rows of `TestRejectedRecordsPush_ReadsTheTakeover` build their state with `primeAhead`. It pushes the prime's records branch upstream, commits transitions into the prime records and plants a takeover on the prime's origin (`internal/shedengine/takeoverrun_integration_test.go:173-184`, `:262-337`). The rows that card 15 folds in from `TestOriginParentRunStatus_ReadsTheTakeover` do the same (`:355-357`).
- On one shared hub, the second such row finds the prime already ahead and the origin already holding the first row's takeover.
- So the guarded state cannot recur, for example the check that exactly one takeover is named (`:195`, `len(takeovers.Takeovers) != 1`).
- The card's claim that "the row that pushes the prime records' branch upstream is the only row that touches the prime's records" is false.
- Fix: keep the prime-touching rows on a hub each, and share a hub only across the rows that touch nothing but their own pair (the three `newDivergedPair` rows and the folded `TestUpstreamRunUnfinished` rows).

**BLOCKING — card 15: `TestReplayFinalizeCheck` rows cannot share one hub.**
Every row keys on the same `endedRun` slug (`internal/shedengine/replayfinalize_integration_test.go`, row loop at `:74-141`).
- Each row commits the ended run's board entry to the shared records bare (`CommitOnBare(... endedRunBoard("done"))`) and writes the prime status at that slug.
- It then asserts that the hub-wide `Pull()` mutations exactly equal one list (`slices.Equal`, `:136-141`).
- On a shared hub, a later row's Pull sees the earlier rows' board commit, replayed records and set-aside tags. The fresh-local-commit state each row guards cannot occur.
- "Its own slug" does not help, because the board entry, the prime status and the asserted mutations are all keyed on `endedRun`.

**MEDIUM — card 33 (decideUndecided): the read-error condition is missing from two branches.**
Today the auto-accept branch requires `readErr == nil && !escalated`, and so does the redeferred-carried branch (`internal/shedadapters/bouncer.go:1436`, `:1448`).
- The card states both conditions only as "no escalation record". An unreadable escalation record (`readErr != nil`, `escalated == false`) can occur at that point.
- As specified, it would reach the auto-accept and the redeferred escalation, which today it cannot.
- The read error has to be part of both conditions in `undecidedFacts` and in the rows.

**MEDIUM — card 18 (decideChildStop): `LeavesToDriver` would be called on a narrower branch than today.**
Today `LeavesToDriver` runs on every non-busy error envelope, whatever the transient class or `restepped` (`internal/shedverbs/loop.go:530`). That is before the `transient != "" && !restepped` check at `:531`.
- The card says the call happens "only when it answers to check the driver's class, on the same branch as today".
- But its rows ("a transient class already re-stepped and a class left to the driver") imply the check is asked only for an un-re-stepped transient.
- Either the call moves to a narrower branch, which D2 forbids, or the card must say the check is asked for every non-busy error envelope.

**LOW — card 19 (decideExitEvidence): the boot id would be read twice or on a different branch.**
`unmarkedExitCause` has one caller, `internal/shedverbs/loopwait.go:279`. It calls `currentBootID` itself in the unmarked branch, even when the recorded boot id is empty (`:297-298`).
- The card moves the boot-id read into `loopExitEvidence` but keeps `unmarkedExitCause(loop LoopSpec, recordedBootID string)`'s signature.
- Kept as it is, that function still reads the boot id: either a second read, or the staged read goes unused.
- If `decideExitEvidence` skips asking for the read when the recorded id is empty (the card's "recorded boot id empty" row), the read leaves the branch it runs on today.
- Fix: re-sign `unmarkedExitCause` to take the read result, and keep the read unconditional in the unmarked branch.

Outside this lens: card 11 changes `Shed.rerouteStuck`'s parameters ("takes the arm") without the re-sign arrow. That belongs to the forced-edits lens.

Tool calls made:
1. Grepped for `unmarkedExitCause` callers and `takeoverrun_integration_test.go`'s `primeAhead`, row and prime-records lines: my context did not hold the takeover rows' prime use or that function's callers.
2. Read the rows and hub setup of `replayfinalize_integration_test.go`: my context held only the explorer's summary, not the per-row slug, board and mutation assertions.
3. Grepped the Burler half spawn loops and resume probes: I needed to confirm that card 36's `decideHalf` states (fork-mismatch, two consecutive failures) exist at each caller.
