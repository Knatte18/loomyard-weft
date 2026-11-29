```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, a list of each behaviour the diff changes and the test that pins it.

**Per behaviour, the test that pins it**

- The behaviour the diff changes: the subtest `TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted` now registers the board's Bolt replayer itself, so it no longer depends on a sibling registering one first (`internal/battencli/readopt_integration_test.go:199`).
  - Pinned by the subtest itself, run alone. Without the line, its reconcile reaches `runLedger()`, which returns `ErrReplayerMissing` (`internal/fabricengine/boltreplay.go:115-121`). The assertions at `readopt_integration_test.go:248` and `:256` then fail, as the board entry's failure excerpt shows. The handler's tier-1 run of the subtest alone passed with the line in place (`2 passed 0 failed`).
  - No test pins that the full package run stays independent of scheduling order. This is a property of the test code, not a production behaviour, and only the subtest's own call can fix it. Running the subtest alone is the only check that can fail, so this is no coverage gap.

The diff adds no production behaviour, no new test and no new assertion.

**Findings**

None.

**Tool calls**

None. My inherited context already held the target file, the replay registry, the board entry's failure excerpt and the handler's two tier-1 runs.
