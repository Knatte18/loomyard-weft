```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F1, F3–F7).

**Findings**

1. **MEDIUM**: `internal/autonomyengine/release.go#offer`, the F3 proposal (narrow `unit.Tasks`, render and fingerprint from the re-read).
   - **Summary:** a project offer can now permanently omit that a remaining draft shares a module label with the member released between the two reads.
   - **Case:** project drafts `a` and `b` share a module label. The plan computes `unit.Waits` while both are drafts, so `b` gets no wait on `a`. The orch releases `a` before the re-read, and the offer mails `b` with the stale `Waits`.
   - **Why it sticks:** `offerFingerprint` hashes only the project and task entries, not `Waits`. The stored narrowed fingerprint therefore equals the next tick's fingerprint, and the corrected line ("b shares a module label with a, which run or stand released") is never sent.
   - **Before the fix:** the stale fingerprint caused a re-offer on the next tick with the right waits. The orch can now release `b` with no `depends_on` on a released task that touches the same module.
   - **Possible change:** recompute the plan from the re-read board, or store the plan read's fingerprint whenever the unit was narrowed.

2. **LOW**: `internal/dobbyengine/runnotice.go`, the `nudgeTakesIdle` branch (F6 proposal: ask again each tick).
   - **Summary:** one failed read on any later tick now releases the held quiet notice while the nudge is still in its wait.
   - **Evidence:** `nudgeTakesIdle` returns false on a `Level` error and on a failed `declaredWait` read (`return read && !waiting`). The notice then goes to a piecer, the batch or the orch. On a failed `DeclaredWait` read, the idle chase itself is held off as unread, yet the notice goes out.
   - **Docs affected:** `internal/dobbyengine/doc.go` still says "The quiet run notice of the idle episode spends no piecer, so the episode reaches a piecer only through its stall".
   - **Possible change:** keep holding the notice when the read fails, and release it only on a successful read that says the nudge no longer takes the stall.

No findings against F1, F4, F5 or F7.

Tool calls:
- `cat mailbox.go` and `grep Hand` in `module.go`: my context lacked how `forwardPost` sets `item.Slug` and orders `endWait` and `batchHeldNotice`.
