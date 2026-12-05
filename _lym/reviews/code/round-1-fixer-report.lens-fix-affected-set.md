```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checks per finding:
- **F1:** the compaction-detection sites are `internal/orchengine/watcher.go:321` (the auto path, now fixed) and `internal/orchengine/watcher_compact.go:177` (the `/compact` cycle). The cycle path owes through `reloadAfterCompaction`, which F6 now pins, so no site is left uncovered.
- **F2 and F3:** `ResetForFreshLaunch` has three non-test callers: `internal/orchcli/start.go:881`, `internal/orchcli/start.go:1039` and `internal/orchengine/watcher.go:862`. The first overwrites both reread fields afterwards. The second is `adoptStrand`, which now sets `RoleRereadOwed`. The third is `resetForOtherStrand`, which keeps the owed flag and clears `RoleRereadOnLaunch`; that is correct, and the F2 test covers it.
- **F4 and F5:** I searched for the old "only a turn end" and "role changed after the launch / lost from context" wording. The only remaining sites are the ones the fixer edited. The `contracts/stencils/stencils.go` doc for `OrchTemplateRestart` does not restate the reread causes.

I created no throwaway repositories.

Tool calls made:
1. A grep of `ResetForFreshLaunch(` and `CompactedSince(` callers and the old doc phrases, because my context held no caller list.
2. A grep for `role_reread`, `RoleRereadOwed` and `restart pointer` across `.md` and `.go` files, to find any other doc site.
3. A grep of those terms in `contracts/stencils/stencils.go` and `internal/orchcli/start.go`, to check each remaining hit.
