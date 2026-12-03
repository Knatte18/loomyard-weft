```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F2, F3, F4).

no findings

Cases tried:
- **F2:** a failed `cmd.Start` now logs twice, once in `spawnSync` and once in the new caller warning. A failed executable lookup or `filepath.Abs` logs once. The claim still returns nil in each case, and the extra line states nothing false.
- **F3:** the new message holds for both deferral causes, a held write lock and an uncommitted change on a replayed path. When the spawn fails, the "pusher is started" info line is followed by the warning that corrects it, which is not a defect under the rubric.
- **F4:** `claimBoardEntry` has one caller, in the `CreateWorktree` closure (`internal/battencli/wire.go:1040`). `ErrClaimPushRefused` is wrapped only for a not-fast-forward push, so "origin refused over a moved ref at Worktree-Create" holds.

Outside my lens: the comment at `internal/battencli/wire.go:1037-1039` says the claim records this machine as the owner, that a failed push refuses the row, and that the synchronous push tells another machine who owns the entry. `SetOwners` says a claim records no owner, and a deferred claim push now returns nil. This fix did not touch that comment.

Tool calls:
- A grep for `claimBoardEntry` callers and for board-claim mentions under `docs`, `contracts` and `_bolt`: my context lacked the claim's call sites.
- A read of `internal/battencli/wire.go:1015-1059`: my context lacked which row calls the claim.

No throwaway repository created.
