```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 and F3 change set against the text and code around it.

**Findings**

1. **LOW.** Changed text: the new comment above `configChangeNotice` in `internal/landingshed/finalize.go` ("A beam's landing also leaves out beam.account and beam.task_account: a new beam drops the values its file forked with, so their absence is no change meant for the parent.").
   - The stated reason covers only an absent key, but the skip also hides a value that was set in the beam after its mark, where tip differs from base and parent.
   - `docs/reference/claude-accounts.md` says "A key set in the beam later is its own and stays, and a landing never carries either key to the parent". The comment this replaced covered that case with "each is the worktree's own setting".
   - The comment needs both reasons for a beam: an absent key is the drop, and a present one is the beam's own setting.
   - The edited notice bullet in `_lym/landing/summary.md` has the same one-sided reason ("so a beam that lands after the drop does not ask its parent to remove its keys").

No other disagreement found:
- The `pawlengine/deps.go` and `doc.go` statements of the drop, the `pawlwiring.go` file header and the accounts reference still hold.
- The `PullRequestDeps.BeamRecord` comment ("nil on every run but a beam's") supports the new beam test in the notice.
- The search found no other statement of the notice's skipped keys that was left stale.

Outside my lens: while the pair is unmarked, any other uncommitted edit to its `beam.yaml` is now committed under the "drop the accounts" subject even when nothing is dropped.

Tool calls:
1. One `grep` over `internal`, `docs` and `cmd` for other statements of the notice's skip rule, including `landingshed/doc.go` and `deps.go`, because the context held only a narrower search.

I created no throwaway repositories.
