```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set.

**MEDIUM: `joinable`, ended-run case (`!run.exit.Abandoned && run.hasRecorded && !run.treeChanged()`, `internal/gatecli/detachfront.go`)**
A run whose own work dirties the tree can lose its failure, and the next run can pass.

- A capped call's tier outlives the cap, leaves a new untracked file and fails on the stray-file rule ("A file new after a tier run fails the run with exit 1", `internal/gatecli/doc.go`, "Stray files").
- It ends between two polls. `tree.json` holds the start identity, so the next poll sees different dirty paths, `joinable` returns false, and the exit-1 result is never printed.
- The fresh run starts with the stray file already present. The file is no longer "new after a tier run", so that run can exit 0.
- A `card-verify` line that writes or commits files and outlasts the cap is likewise rerun instead of delivered, and again on each later poll if every run changes the dirty paths or HEAD's tree and ends between polls.

This follows the review's F1 proposal. The review says it restores the behaviour from before the branch, so it is not new relative to that baseline. It is a regression against the pre-fix branch head, which delivered these results. No test covers the case.

Other branches checked, no findings:

- **`treeChanged` and `hasRecorded`:** a missing or malformed `tree.json` gives no change while the run goes on, and no join once it has ended.
- **`stillOnTree` and `StillOnTree`:** a failed `rev-parse` or `git status` records nothing. The one production caller and the test caller both match the new signature.
- **Failed output copy (F3):** over a changed tree, the next call now supersedes the run, so the stderr line's advice holds.
- **Tests:** the changed `TestJoinable` rows, the `TestStillOnTree` row and the `TestGreenRunRecordPass` row were each seen failing with their code broken.

Further tool calls: none. No throwaway repositories created.
