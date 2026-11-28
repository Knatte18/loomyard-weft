```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency lens: does the round-2 change set to cards 2, 3 and 5 agree with the sibling cards, rows and cross-references it touches?

no findings

What I checked:
- **Card 2 against card 1.** The new F21 seam row asserts that "the failed step is the task branch's delete on origin". That matches the task-delete failure step in today's `failedRemoteSteps` (`remoteteardown.go:262-263`), which card 1's `FailedTeardownSteps` takes over.
- **Card 2 against card 5.** These now agree in three places:
  - Card 2's `TestTeardownChild` wording ("as `pushOwedTagsByRule` runs it for the gone-pair settle and the remote-warp sweep") matches card 5's seam-call runner.
  - Both cards list `TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate`, card 2 under Edit and card 5 under Edit, and card 5 keeps "the broken-origin row card 2 adds". Card 2 describes it as one row with two cases, which fits the singular.
  - Card 5's kept `TestCleanupRemoteWarp_FailedTagPushKeepsTheCandidate` uses `strings.Contains` on `e.Error`. It still passes when `Error` is the seam outcome's `Detail`.
- **Leftover references.** No other card mentions `PushOwedTagsByRuleForTest`, the task-tip `ReadFailure`, `Snapshot.Teardown`, the `removeBeforeWeftDeleteHook` holder or "the reread pair".
- **Card 3.** The removed-pair facts are named the same way in Facts, the Action list, `RemovalJob`, `RemovalResult` and `TestRemoval`.

Outside this lens, and text the round did not change: card 3 line 105 says a list that ends on a failed action returns "that runner's own error". The failed-sibling ending returns today's wrapping text, `warp worktree removed, but weft teardown failed and the weft worktree remains at …` (`remove.go:452-456`), and that sentence does not say which layer adds it.

Tool calls:
1. Grepped cards 00, 01, 04 and 06-09 for the terms the fix touched, because the context did not hold the sibling cards.
2. Grepped `failedRemoteSteps` in `remoteteardown.go`, to confirm that a task-delete failed step exists for the F21 row's assertion. The context did not hold that function.
