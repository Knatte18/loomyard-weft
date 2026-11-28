```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked the round-3 changes to cards 7, 9 and 10 against their sibling cards, the overview, the decision record's criteria and the PATTERN entry they invoke. I found three problems.

1. **MEDIUM — card 9, the new `RecordsToHold` sentence.** It says the closure "reads the member's held records commit from the ledger through `pushledger.Read`". That disagrees with card 9's own `Deps` contract, which gives `RecordsToHold` as "the oldest one origin lacks, as `oldestHeldRecords` picks it, or records".
   - The real `oldestHeldRecords` (`internal/loomcli/landingdeps.go:993-1004`) returns `records` when no standing landing of the run exists or its `RecordsCommit` is empty. It returns the earlier commit only when `records` descends from it.
   - The sentence as written has no "or records" case. A first batch has no standing landing, so the main row ("one landing per run with its own landing commit") gets no defined value from the closure.
   - The failure row (an unreadable ledger file) still agrees with the closure.

2. **LOW — card 9 line 155, next to the changed text.** It still says the D6 pusher criterion is planned in loomcli because "`queueHub` in `landingshed_test` cannot build loomcli's ledger writer". Card 7 now has `queueHub` write ledger landings through `runpusher.RecordLanding` on `runpusher.ParentTarget`, and card 9's `WriteLedgerLanding` closure now passes each call there. The reason line now reads as stale. The real argument is that loomcli's hold logic (`recordHeldLanding`/`oldestHeldRecords`) is unexported.

3. **LOW — card 7's new Create `spentFixerSeats` beside card 10's `finalizingSeats`.** Both are `FixerSeats` fakes in `package landingshed_test`.
   - `PATTERN-test-stand-ins` ("Something outside the repository") says each outside thing has one stand-in per boundary, kept in one place.
   - The F22 ruling names "a `FixerSeats` fake", singular.
   - Card 10 does not say that `finalizingSeats` builds on `spentFixerSeats` or replaces it, so the plan now holds two stand-ins for one boundary with no stated relation.

No stale references remain to the removed `lockReadingResolver`, `TestFinalize_QueueEntryAndOutcome`, `finalizeGateFixture` or `newFinalizeAt`. The fixer's own grep showed only the deliberate mention at card 7:116. The overview names none of them.

Tool calls:
- One Bash call grepping `00-overview.md` for references to card 7, tier0 and stand-ins. My context did not hold the overview.
- In the same call, the body of `oldestHeldRecords` in `internal/loomcli/landingdeps.go`. My context showed only its call site.
