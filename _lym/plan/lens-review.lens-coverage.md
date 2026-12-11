```yaml
lens: coverage
outcome: reported
```

Coverage lens findings for the bolt-squash-daily plan, cards 1–9:

1. **MEDIUM — D3 abort in the verb is never driven by a test.** Card 5 step 3 sends a `CheckSquashedChain` error to `BoltSquashFailed` with nothing pushed. `TestCheckSquashedChain` (card 2) tests only the pure check. No subtest of `TestBoltSquash_FoldsOriginAndRealignsBothClones` makes the check fail inside `Bolt.Squash`. This branch guards the force-push against a lossy rebuild, so a broken connection between the check and the push lands wrong history on origin. Evidence: card 5's test subtests are Lease, Baseline, Days, Replay and Expiry; none injects a bad rebuild.

2. **MEDIUM — D5 step 2 divergence abort has no test.** Card 5 step 2 ends the attempt when the local tip differs from the upstream. If that compare were wrong, the rebuild would come from the local tip but be leased on origin's tip. The lease would pass and drop origin's newer board commits, which is data loss. Neither the flow test nor the dobby test reaches this exit. Evidence: card 5 step 2 and its test list.

3. **MEDIUM — D7/acceptance "no old commit is reachable from any ref or reflog of either clone" is narrowed.** Card 5's Expiry check skips "the fixture's own commits", which the baseline folds too. It also checks only the chain read before the first squash. That leaves out:
   - the commits the first squash wrote and the second squash replaced;
   - the second clone's own lease-hook commit, whose twin replaces it.
   The card gives no reason for skipping the fixture commits. If another ref really reaches them, the card should say which. Otherwise the assertion should cover every pre-squash commit. Evidence: card 5's "Expiry" bullet, against the record's acceptance criteria.

4. **MEDIUM — the verb ignores the skip-push guard.** Card 5 steps 1 and 5 pass `SyncOptions{}` to `Bolt.Push` and `Bolt.Pull`. Step 4's `UpdateRemoteBranchLeased` checks nothing. So with `FABRIC_SKIP_GIT=1` or `FABRIC_SKIP_PUSH=1` set, the verb still force-pushes weft. Every other dobby Bolt call honours those through `EnvSyncOptions()`. Card 5's Intent names no such bound, and no test reaches it. Evidence: `internal/fabricengine/fabric.go:98-103`, `internal/beamcli/dobbybolt.go:20`, card 5 steps 1 and 4.

5. **LOW — D2 says "rebuilt from the same inputs each time"; the plan keeps the folded prefix in place instead.** Both keep the commit ids, and the Days subtest checks the baseline SHA is unchanged. But the overview's Shared Decisions bullet presents keeping in place as D2 without saying it departs from the record's wording. Evidence: decision record D2, last bullet but one; overview Shared Decisions bullet 1.

6. **LOW — a `TestCheckSquashedChain` row name contradicts the card's own terms.** Card 2 uses "Kept" for the folded prefix, which is checked by SHA. Committers are checked on the `Rest` commits. So the row `AKeptCommitWhoseCommitterDiffersFails` names a check the card does not define. The row should say a `Rest` commit, or it will be written against the wrong commits. Evidence: card 2's `CheckSquashedChain` bullets and its row list.

7. **LOW — the Days subtest leaves out the committer.** The acceptance criterion asks only for trees, so it is met. But D3's check covers authors and committers with dates, and card 5 compares "tree, message and author" only. A rebuild that drops committers would pass the flow test unless the check catches it, which ties back to finding 1. Evidence: card 5's Days bullet; D3.

The pause read is correct as planned: `PauseCovers("")` covers only a hub-scoped entry (`internal/pauserecord/record.go:154-156`), so it is not a finding.

Every other decision and criterion is carried by a card and reached by a test:
- **D1:** card 5, flow test.
- **D2:** card 2, `TestPlanBoltSquash`. Its rows match the record's rows.
- **D4:** cards 7 and 8, `TestSquashBoardDaily`.
- **D5:** card 5. Lease refusal and the realign are reached.
- **D7:** card 4, the reconcile subtest extension.
- **D8:** cards 6 and 7, `TestSquashBoardDaily` with exact whats.
- **D9, PATTERN changes and the template comment:** card 9 and card 8. These are review-only criteria and need no test.

Further calls:
- `internal/pauserecord/record.go` `covers` and `Covering`, plus `internal/fabricengine/fabric.go` `EnvSyncOptions`: my context lacked how an empty slug is covered and what the env sync options carry.
