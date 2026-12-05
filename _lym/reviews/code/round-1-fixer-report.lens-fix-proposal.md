```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (narrow the want list to "Never commit") through the fix-proposal lens.

Findings: no findings.

Challenge cases I built:
- **Swap removed.** The red-check run shows the test failing with the swap broken, at the "Never commit" presence check and the "Commit each one" absence check. The narrowed test therefore still detects the swap.
- **Dropped "a.txt".** The plain gate's findings also name "a.txt" (shown in the red-check output). The assertion separated nothing, so dropping it loses no coverage.
- **Dropped "put each changed file back".** `TestUndoCleanGate` in `internal/loomshed/cleangate_integration_test.go:95-99` already pins it, per the review. The wording is not lost.
- **Gate not wired to the worktree.** The test still calls `gate[0].Gate()` and checks `Passed` is false over the stray edit. A gate built on the wrong root would pass here, and the test would catch that.

Tool calls made: none. My context already held every file and the red-check output.
