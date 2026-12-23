```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed.

**LOW: F2, the retry path can still type a stale away state.**
- **Changed text:** `typeReloadStep` sends `WithPresence(w.paths, st.PendingResume)`, and the `State.PendingResume` comment says "resuming types it with the away state of that moment".
- **Problem:** `sendStep` saves that composed string in `Pending.Text` before calling creel. If the inject fails, `recoverPending` (`watcher.go:614-620`) resends `pending.Text` unchanged on later ticks, so the state line is not recomputed.
- **Case:** creel is down when the pointer step is queued, the operator comes back, creel returns. The pointer then says "operator is away". This is the F2 defect on the failure path, and it also makes the comment false there. `TestWatcher_ResumeSendErrorResendsOnce` exercises this path.
- **Possible fix:** for the pointer step, keep adoption matching on `pending.Text`, and recompose from `PendingResume` only when nothing was adopted and the step is sent again.

I found nothing else against the other proposals carried out as proposed.

Calls made:
- A grep of `role-slack.md`, `orch-role.md` and `docs/slack-app.md`, plus a span of `toggle.go`, to find statements about the F3 and F4 behaviour that my context lacked.
- A read of `contracts/orchrole/role-slack.md`, because the grep showed only fragments of its reply rule.

No throwaway repository was created.
