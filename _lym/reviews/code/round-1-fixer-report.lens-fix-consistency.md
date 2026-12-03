```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F2/F3/F4 fix change set against its surroundings.

Findings:

1. **LOW**: `internal/boardengine/doc.go:105-106`, twin of the F4 correction in `stopclass.go:13`.
   The `SetOwners` paragraph still says "and a push a held lock keeps deferring is refused naming `lym board sync`", with no exception for a claim.
   Evidence: `pushOwnerCommit` returns nil for `claim` at `attempt == 2` and refuses only a non-claim write. `SetOwners`'s own doc says "bar a claim's", and `doc.go:447-448` states the exception. The branch left this sentence unchanged and neither fix commit touched it. A claim goes through `SetOwners` (`internal/battencli/owner.go:229`).

2. **LOW**: `SetOwners` doc (`ownerset.go:135`, "A claim's push that a held lock keeps deferred is left to the board's background pusher") and `doc.go:447` ("whose push a held board lock still defers"), twins of the F3 log-message change.
   F3 removed the held lock as the stated cause because an uncommitted change on a replayed path defers too (`pushclassified.go:1026`, `:1069`) and takes the same branch. These two sentences, added by this branch, still name only the lock. Each is true for the lock case but incomplete: the line just above in `SetOwners` ("bar a claim's") and the `pushOwnerCommit` doc ("A claim whose second push is still deferred") are cause-neutral. The case is narrow.

3. **LOW**: `_lym/landing/summary.md`, the last "What changes" bullet.
   It lists the doc comments updated to describe the narrower refusal (`ErrClaimPushRefused`, `SetOwners`, `pushOwnerCommit`, `shedengine.TransientBoardClaim`, the concurrency section). Commit `aac1168cf` also rewrote the `stopclass.ClassBoardClaim` doc, which the list omits.

I found no other twin of the changed log message or of the removed `_ = SpawnSync` comment. The `docs/research` hits for "held lock, moved ref" are dated measurements.

Tool calls:
- `git grep` for held-lock and claim-deferral wording across the repository: my context only had a search of `internal` and `docs` filtered to lines naming "claim".
- Lines 94-114 of `internal/boardengine/doc.go`: my context held only that file from line 420.

No throwaway repositories created.
