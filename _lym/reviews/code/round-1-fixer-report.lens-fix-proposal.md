```yaml
lens: fix-proposal
outcome: reported
```

Checked the reviewer's proposals for F1–F4 as carried out: one LOW, on F1. I built no breaking case for F2, F3 or F4.

**LOW — F1, `internal/runpusher/parent.go#pushParent`, the new `holdWholeParentPush` call and `TestHoldWholeParentPush`**

The proposed extraction pins the decision but not that `pushParent` acts on it.

- **Case:** delete `if whole, stop := holdWholeParentPush(...); stop { return whole, false, nil }`, or ignore `stop`. With a parent owned elsewhere and a landing standing, control reaches `decideParentPush` and `PushTip` pushes to a parent another machine owns.
- **No test catches it:** from reading the code, `TestHoldWholeParentPush` still passes, and my grep of `*_test.go` found no test that gives `runpusher.ParentDeps` an owned parent and checks that nothing is pushed. I did not run the break.
- **A cheap seam exists:** `internal/runpusher/run_test.go:481` already builds a fake `runpusher.ParentDeps`. One case there with `ParentOwner` returning another machine, asserting `PushTip` is not called, would close it without real git.
- **Weight:** the review says the record accepts the loss of real-git wiring proof. It does not say the owner guard must stay unproven over fakes.

Calls made:
1. Grep of `*_test.go` for `ParentOwner`, `pushParent` and `settleParent`, because my context did not show which tests drive the owner guard.
2. `git show 3241a8361` and a `git grep` of the base's tests, to check F4's "three of them held only by hub tests", which my context did not show. It holds as far as the output shows.
3. Grep for the owned-parent refusal text and for fake `ParentDeps` in the runpusher tests, to confirm no remaining test covers the hold and that a fake seam exists.

I created no throwaway repositories.
