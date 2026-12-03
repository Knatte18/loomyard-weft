```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals for the findings the fixer applied as proposed (F1, F2, F4, F5, F8).

Proposals checked as proposed: F1, F2, F4, F5, F8. F3, F6 and F7 were fixed differently, so they are outside this lens.

**MEDIUM: F2, `internal/battencli/accountpick.go#firstSessionKindAndModel`.** The proposed fallback to the prime's lookup reads the prime's local layer, which the run never reads.
- **Case:** the prime's `.lym` holds `drift.local.yaml` with `enabled: true`, or `darn.local.yaml` with `writer: sonnet`, and the task's run settings and profile say nothing about that key.
- **Result:** `configreg.OverlaySettingLookup(documents, configreg.SettingLookup(fabricengine.ConfigDirs(prime)))` falls through to a stack that includes `LayerLocal` under the prime anchor (`configengine.LayerFile` applies it whenever `Anchor` is set). The reservation then names `Drift-Expect` or `sonnet`.
- **What the run reads:** the task worktree's local layer is only what Seed-Child writes from the prepared documents. `RemoveLocalOverrides` deletes every other module's local file there (`wire.go`), so the run launches `Darn-Write` on the unoverridden model.
- **Review premise left open:** the review's F2 issue text names this ("The prime's anchor also stacks the prime's own worktree and local files, which no task worktree reads"), but its `fix` key keeps the hub lookup.
- **Text that overstates it:** `docs/reference/claude-accounts.md` now says "It reads the settings with the task's run profile and run settings laid over the hub's, as Seed-Child lays them". The prime's untracked local files are not the hub's settings, and Seed-Child lays nothing over them. The doc comment's "over the settings prime reads, as the run's seeding lays them" has the same gap.
- **Possible related gap, unverified:** a task under a beam may take its tracked worktree-layer config from the beam's records branch rather than the prime's. I did not confirm which branch a beam member's pair forks from.

I found no breaking case for the other proposals:
- **F1:** every error return of `firstSessionKindAndModel` leaves `kind` and `model` empty, and the reservation error still propagates.
- **F4:** an empty or non-string setting now reserves nothing, which is the conservative answer.
- **F5:** `board.DecisionRecord(slug)` is the same read `seedDiscussedRecord` makes for a task worktree's own run.
- **F8:** `DiscussionModel` holds the same module and key as the literal it replaced.

Throwaway repositories created: none.

Tool calls:
1. One grep over `internal/hubgeom` and `wire.go` for `TaskSettingChain`/`ParentOf`, to see whether beam members resolve settings through a parent worktree. My context lacked it, and it did not settle which branch the pair forks from.
