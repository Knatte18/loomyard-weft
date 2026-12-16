```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Checks per finding:
- **F1:** `beamOrchDown` now reads the origin through `fabricengine.ReadOriginFor(prime, slug)`. That is the same call, with the same arguments, as the sibling sites at `internal/beamcli/deps.go:142` and `:243` and `dobbyagents.go:238`.
  - The `beamOrchDown` doc comment, the `orchview.go` file header and the summary's "pair not yet marked gets no such line" all still match the new order.
  - No test or other site references the old "resolve the worktree" error from `beamOrchDown`. The remaining `resolve the worktree` strings (`orchview.go:29`, `target.go:64`, `start.go:61`) belong to other functions.
- **F2:** I scanned the added doc-comment lines in the diff for other glued symbol names. None turned up, so the space-dropping edit has no twin.
- **F3:** `_lym/landing/summary.md` is the only file with a blast-radius line, so there is no twin to update. The validator accepted `cli`.
- **Commits:** the F3 edit is in the working tree only, because `_lym` is not tracked by the repository. That is expected, not a defect.

Throwaway repositories created: none.

Tool calls:
1. One Bash call: `git diff` of the added `internal` comment lines plus a grep of `internal/beamcli` for `beamOrchDown`, `ReadOriginFor` and `resolve the worktree`. My context had neither the diff's other comments nor the sibling callers.
