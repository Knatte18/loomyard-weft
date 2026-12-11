```yaml
lens: fix-claims
outcome: reported
```

Checked the fix-claims lens: whether every claim the fix added or rewrote holds against the code at HEAD.

Claims checked and found to hold:
- **`UpdateRemoteBranchLeased`'s push entry.** It calls `recordLandedPush` (`internal/gitrepo/push.go:430`, defined at `push.go:184`), which records the push through `moveTrackingRef`. That runs `update-ref -m PushReflogSubject` (`internal/gitrepo/pushdestination.go:147`), and `TrackingValues` breaks at that subject (`internal/fabriccore/rewrite.go:43`).
- **`gitrepo.Repo.Reflog` exists** (`internal/gitrepo/refscan.go:200`).
- **`gitrepo.Repo.Clone` passes no `--bare`** (`internal/gitrepo/setup.go:22-34`).
- **`housekeepStores` has one production caller**, `SeamPairHandOver` (`internal/fabricengine/runners.go:658`). That backs "only at a pair removal's compaction".
- **A Bolt that only trails origin is fast-forwarded by the pull.** The Bolt pull rule fast-forwards when `Ahead` is empty (`internal/fabriccore/boltpull.go:93-99`), and `Bolt.Pull` exists (`internal/fabricengine/bolt.go:264`).
- **The one-day prune expiry.** `gcPruneExpire = "1.day.ago"` (`internal/fabricengine/housekeeping.go:66`).
- **D5 step 4 and the plan-writer note name an existing function.** `UpdateRemoteBranchLeased` exists (`internal/gitrepo/push.go:418`).

Findings:

1. MEDIUM — D6, last bullet: "the entry the verdict reads survives until a full gc 30 days after the fetch that moved past it".
   The 30-day window starts at the wrong time.
   `gc.reflogExpireUnreachable` measures an entry's age from that entry's own timestamp, which is when a fetch moved the ref *to* T, not when a later fetch moved past it.
   So if a Bolt's T entry is already over 30 days old, the first gc after the forced fetch drops it at once.
   Also, `runAutoGC` runs `git gc --auto` at a pair removal, and that expires reflog entries too whenever it triggers, so this is not only a full gc.
   Evidence: git-reflog(1) on `--expire-unreachable` ("prune entries older than &lt;time&gt; that are not reachable from the current tip"). The housekeeping gc calls (housekeeping.go lines 165-167 and 219-223) pass no `gc.reflogExpire*` override.
   The wording came over from F7's proposed fix.

2. LOW — D7 Bound: "the expiry drops only entries their ref's current tip no longer reaches".
   This does not hold for the Bolt worktree's HEAD reflog, which D7 also expires.
   For HEAD, git's reflog expiry judges reachability against every ref's tip, not HEAD's own tip; I recall this from git's source (`builtin/reflog.c` handles HEAD that way) and did not check it in a repository.
   The outcome D7 needs still holds after a realign, but the bound as written is inexact for that reflog.

No throwaway repository was created.

Tool calls:
- Read the gc arguments in `internal/fabricengine/housekeeping.go` (lines 155-230), grepped for `gc.reflogExpire` overrides and located `recordLandedPush` and `moveTrackingRef`. My context had only the top of that file and the line numbers, not the gc arguments or the push-recording chain.
- Read `internal/gitrepo/push.go:184-196` to confirm `recordLandedPush` records the tracking ref. My context did not show that function's body.
