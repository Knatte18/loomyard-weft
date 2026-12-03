```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 fix (`bce91d13d`).

no findings

What I traced:
- **Catch-up error:** `catchUpRun` returns before `noticeDetached`, so the marker is untouched.
- **Detached listed:** a post error or `posted=false` warns or returns without writing the marker, so the next pass retries. A successful post writes it, and later detached passes skip the post.
- **Detached not listed:** the marker is removed, and an absent file is ignored. This runs before the `HandedOver` refusal and does not change that refusal.
- **Filesystem failures:** an unreadable marker suppresses the post with a warning. A failed marker write re-posts on the next pass. Neither refuses the pass.
- **Wiring:** `wire` fills `catchUpNotice` with `notifyRunParent(location, slug, …)`. The route to the pair's parent reads the origin record from files and shows no dependence on the code worktree's branch in what I read. A nil seam on hand-populated receivers returns before `c.location` is used.
- **Test:** the red check failed with the once-only guard removed. By reading the code, dropping the `noticeDetached` call or the `os.Remove` would also fail the step counts, though neither break was run. The test's scratch path lies under its temp hub.

Tool calls (4 of 6), each reading code my context lacked:
1. `runNoticeSite`, `noticeSite`, `NotifyParent` and `postNotice`: the notice route for a present pair.
2. The orch strand lookups and the `battenPreRun` callers: where the seam is reached.
3. `notifyPrime` and `postSigned`: the `posted` and error results the marker logic depends on.
4. `orchroute.FromPair`, `hubgeom.ParentOf`, `hubgeom.ResolveParent` and `ReadOriginFor` (two commands): whether parent resolution depends on a checked-out branch.

I created no throwaway repositories.
