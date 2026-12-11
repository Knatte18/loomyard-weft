```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F1, F4, F3, and the first half of F2).

1. **MEDIUM**: F4, as proposed, swallows an invalid anchor marker.
   - **Changed text:** `internal/battencli/dobbyreads.go`, `dobbyRunViews`, where a `lymcwd.NamedWorktree` error now goes to `unreadableRunRecords.Fail` and `continue`.
   - **Contract it breaks:** `battenRunsWhere`'s doc (`dobbyreads.go:69-70`) says an invalid anchor marker "is not skipped like a read failure" and that the call returns an error wrapping `lymcwd.ErrInvalidAnchor`. The doc near line 115 says the same of another read.
   - **Case:** a long-lived dobby holds `DobbyParents.known[slug]` for a run with a recorded origin, so `Of` returns it without reading the anchor (`dobbyparents.go:40-42`). The pair's marker then turns invalid. `battenRunsWhere` passes, and only the in-loop `NamedWorktree` can raise the error. Before F4 the call failed with it; now the run is left out with a Warn.
   - **Tests:** `internal/beamcli/dobbypairanchor_test.go`, `InvalidMarkerRefusesTheRunsAndLeavesThePairOutOfTheWatch`, uses fresh parents, so it does not reach this path. The fixer's gate run did not include `internal/beamcli`.
   - **Possible change:** return the error when `errors.Is(err, lymcwd.ErrInvalidAnchor)`, and skip the run on any other error.

2. **LOW**: F3's proposed wording does not match the rule the code keeps after F2 was fixed differently.
   - **Changed text:** the `internal/dobbyengine/doc.go` run watch bullet, "or is unchanged since a read that matched the listing".
   - **Evidence:** when the child status is gone, a not-found read still records `ChildSeen` as zero, and on later ticks nothing has changed since that read. The doc then reads as exempting halted, but `childCurrent = !written && !run.ChildStatusModified.IsZero()` counts it as a stop. `AHaltedStateOverAChildKeptFromAGoneStatusIsAStop` pins that.
   - **Possible change:** add "and the listed child status is there", as the `readWatchedRun` doc already does.

I found no breaking case for F1 or for F2's mismatch return.

Tool calls:
- Read `dobbypairanchor_test.go` (the grep for the parent lookup chained after it matched nothing): my context showed only one line of that test.
- Grepped `DobbyParents.Of`/`DriverOf` and `ErrInvalidAnchor`: my context did not show the parent cache.

I created no throwaway repositories.
