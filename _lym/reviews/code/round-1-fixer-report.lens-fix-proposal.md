```yaml
lens: fix-proposal
outcome: reported
```

I checked the proposals behind F1, F2 and F3, which you carried out, plus the reworded F4 and F5 text. I found nothing wrong.

- **F1**: The outcome lists five slugs, and each one matches a commit on the branch, including `100d64660` for the two doc faults. The other six filed faults are untouched, so `open` stays right. The `researchpreamble_test.go` check passed in tier0.
- **F2**: The descendant gate is a real child of the holding stand-in, and the red-check showed the test fails when inheritance breaks. The descendant and the sibling call both write the green record, but those writes go through `updateGreen` (`green.go:197`) rather than a plain write, so the shared record is safe. Once the descendant's stand-in exits, it holds no slot, so `requireFree` still holds.
- **F3**: The new lines match `runBuild` and `rerunCrashedBuild` in `build.go`. A crashed build runs once more after the rerun delay, inside the same hold. Each run gets its own `gate.build.timeout_min` through `attemptBuild`. The build runs once per call.
- **F4 and F5**: `Pool.Inherited` (`pool.go:506`) accepts a slot only when its holder is this process or an ancestor of it. The new wording in `steprun.go` and `detach.go` says the same.

I created no throwaway repository.

Tool calls:
- One grep of `green.go` and `pool.go`, to check how concurrent green-record writes are made and what `Pool.Inherited` checks. My context had neither file.
