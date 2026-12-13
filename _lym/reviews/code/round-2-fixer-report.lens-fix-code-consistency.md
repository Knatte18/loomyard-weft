```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1/F2 fix change set for agreement with its siblings, docs and the sets it had to cover.

Sets left unchecked: none. I reran the F2 text search and searched for other places that can hold `beam.triage_batch_min` for F1.

**MEDIUM: run profiles can still hold a short `beam.triage_batch_min` that nothing flags**
- **Changed text:** `internal/dobbyengine/reinterpret.go` (`FlagTriageBatchCap` and the new `FlagTriageBatchCapEntries`), and the design bullet in `_lym/landing/summary.md`.
- **What's missed:** the change now judges the hub and worktree `beam.yaml` files and board entries' `run_settings`, but not the `beam` blocks of the hub's `profiles.yaml`.
- **Evidence a profile can hold it:** `PrepareRunSettings` takes a profile block as module-keyed run settings, and the key is `CategoryNone` (`internal/dobbyengine/config.go:225`).
- **Twin elsewhere:** every earlier beam value change has a profiles counterpart (`profiles-pull-request-modes`, `profiles-autonomy-full` and `profiles-autonomy-levels` in `internal/configreg/configreg.go`). This one has none.
- **Effect:** beam worktrees already seeded from such a profile are caught by the worktree-file scan. A beam seeded from it later gets the short cap in its local layer, which notes under that beam read, with no flag. I did not trace the Seed-Child code; the local-layer rewrite is as `PATTERN-config-layers` states it.

**LOW: commit subject cites a finding this round doesn't have**
- **Changed text:** commit `637b89942`, "boardcli: fix F3 — bring cli.go back within its file-length ratchet entry".
- **Evidence:** the round-2 review has only F1 and F2. The line that broke the limit came from the earlier round's commit `46f792a04`. The commit can't be amended, so the fixer-report should say this.

No throwaway repositories created.

Tool calls:
1. Grepped `internal/runprofile` and `PrepareRunSettings` to learn whether a profile can carry the triage key; my context had no profile code.
2. Grepped docs and packages for text on how a filing run is judged; my context held only parts of those files.
