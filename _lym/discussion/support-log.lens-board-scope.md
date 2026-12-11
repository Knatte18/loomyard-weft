```yaml
lens: board-scope
outcome: reported
```

Board-scope lens review of the weft-history-squash decision record and support log.

**Findings**

1. `decision` · MEDIUM · Scope (D1) and Open risks — The entry asks to squash "old weft history" and says "A force-push of weft is data risk; the design needs a Discussion with the operator." This session ran autonomously, so no operator took part. The record also narrows the scope to Bolt's board branch, leaving out `main-weft` (20,256 commits) and the archive tags (181.3 MiB).
   Evidence: the entry body (`lym board get`). The record's Open risks bullet asks the parent to confirm the scope, but does not say that the entry wants an operator discussion before any force-push.
   Question for the run's parent: does an autonomous design, behind a default-off switch, meet the entry's requirement for an operator discussion? And is a squash of the board branch alone, with the archive tags left to D9's note, the task the operator wants?

2. LOW · D4 — The entry asks for a squash "run by lym, never by hand". D4 adds `fabric.bolt_squash`, default `false`, which the operator has to turn on once.
   Evidence: the entry's Idea section against D4's bound. This is a justified departure, not a contradiction, but the record never says it departs from the entry's wording. One clause in Open risks would cover it, or in the parent question of finding 1.

3. LOW · D5 and D7 — The entry names `rebase --onto` and `gc --prune=now` as its mechanism. The record replaces them with a fast-import rebuild and housekeeping's pruning. It gives its reasons in the support log's Rejected alternatives and in D3 and D7. The entry presents these as an idea, so this is no finding beyond noting that the record handles it. No action needed.

**Goal points of the entry**
- A daily fold of the day 7 to 8 days back, with the last week kept in full: met (D2).
- A first run that makes one baseline: met (D2).
- Build with commit-tree and rebase, push with `--force-with-lease`, then reflog expire and `gc --prune=now`: the lease and the reflog expiry are met (D5, D7). The rest is replaced, with its reasons stated (D3, D7).
- Run where no session writes weft: met another way, through Bolt's locks and the lease (D5).
- Every weft checkout realigns, with a reset to origin after pushing what is pending: met for Bolt checkouts (D6, and step 1 of D5). Records checkouts are not rewritten, so they need no realign.
- Other branches and tags moved or removed: holds, since no branch or tag other than `main`, `origin/main` and `origin/HEAD` reaches the board branch's history (Constraints).
- The remote frees space only after the host's own gc: acknowledged in Scope.
- Measure before building: met (Constraints).
- A Discussion with the operator: not met, since the session ran autonomously; see finding 1.

**Entries, peers and parent commits checked**
- `raddle-files-rel-followup-51b9b4` (Darn-Write) changes `internal/boardengine/replay.go`, which holds the Bolt replayers D6 replays through. The overlap is text only, with no design conflict, though the plan writer should know.
- `strand-identity-tent-check`, `finalize-narrow-tiers` and `dobby-friction-reflection` (all at Finalize) change `internal/dobbyengine/loop.go` and `doc.go`, where D4's trigger also lands. Text overlap only, no conflict.
- `autonomy-forwards-prune` adds another dobby prune job in `autonomyengine`. No conflict.
- `autonomy-slack-knockoffs`, `code-round2-verify-fix` and `pr-record-committer-doc`: no conflict.
- No other entry on the board touches weft history, housekeeping or archive tags, and D9's note duplicates no entry.
- `lym loom peers` lists no parent commits.

**Decision notes**
`lym board list` shows no `Decision for weft-history-squash:` note, and the record has no `Added after Discussion` entries. I could reach every note I looked for.

**Tool calls**
- `lym loom peers`: my context held the board list and this task's entry but not the run's peers or parent commits.
