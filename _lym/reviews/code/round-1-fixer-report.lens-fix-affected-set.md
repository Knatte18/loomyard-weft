```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the set-shaped findings.

Findings left unchecked: none. F3 is `decision`-class and was not part of the change.

- **F2:** no `EndedAt`, `ended_at`, "had not replied" or "stalled again" remains in the searched code and docs. Every caller of `carryNudge`, `nudgeFirst` and `chaseStall` matches the new signature.
- **F1:** the `nudge-await` sites (action, order, `stopclass_test` row, overview table row) are covered.
- **F4:** the one nudge wait clock now gets `pause.Intervals`.
- **F6:** the orch role's list now has the `[dobby nudge]` line, and I found no second list of dobby line kinds that needs it.

Findings:

- **LOW**
  - **Changed text:** the F4 wait behaviour, as described in `internal/dobbyengine/doc.go` ("The dobby's nudge"), `docs/overview.md` (the nudge paragraph) and the `nudgeReplyWait` comment in `nudge.go`.
  - **Summary:** all three still describe the wait as "awake time" only, though it now also leaves out paused intervals.
  - **Evidence:** `nudge.go` calls `pauserecord.AwakeSince(nudge.At, now, sleeps, paused)`. Only the `nudgeFirst` doc comment says "net of sleeps and paused".

Tool calls:
1. Grep for the removed `EndedAt` wording and the changed-signature callers, because my context had only the pre-fix search.
2. Grep for the `[dobby nudge]`, `[dobby chase]` and `nudge-await` sites, because my context did not show every list of line kinds.

No throwaway repositories created.
