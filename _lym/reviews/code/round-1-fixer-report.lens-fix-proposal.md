```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal, as carried into the reworded comment.

no findings

The proposal's one unverified premise holds. A `--layer default` set goes `setModule` (`internal/configcli/configcli.go:270-274`) → `setHubWide` → `writeHubWide`, which commits through the hub-commit seam (`internal/configcli/hubwide.go:541`). That seam is `CommitWritten` with `EnvSyncOptions()`, and under `SkipGit` it writes but commits nothing (`internal/fabricengine/bolt.go:83-84`).

The new wording is also true of where the step sits. It comes after every step that wants the checkout clean, and the one step after it sets `BOARD_SKIP_GIT`.

Tool calls (no throwaway repository created):
- `grep` over `internal/configcli/*.go` for the commit seam and `LayerDefault`: my context did not show which writes reach the hub commit.
- `Read` of `configcli.go:254-293`: my context did not show how a default-layer set is routed.
