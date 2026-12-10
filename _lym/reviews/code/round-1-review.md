---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2351
    summary: The overview's autonomy section says held-turn notices are batched only during the wait after a relayed answer, and omits the new hold while an answerer works on the agent's question.
    fix: "In docs/overview.md, after line 2351 (the end of the paragraph on the wait after a relayed answer), add sentences that state the new behaviour in the paragraph's own terms: while an answerer works on a run agent's question, each held-turn notice of that agent is held back, the newest one kept; it goes to the orch, ahead of the question, only when the answerer hands the question on; a relayed answer, or an answerer ended with no hand-on, drops it, as does a post or question of the agent's own."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/autonomyengine/answerer.go:430
    summary: "handOnQuestion's comment says a retry mails the batched notice once, but a failed putAnswerer after a successful mailBatched leaves Held on disk, so the next tick's hand-on retry mails the notice again."
    fix: "In internal/autonomyengine/answerer.go, replace the comment line \"The entry then drops it, so a retry mails it once.\" (line 430) with a line that claims only what holds: the entry drops the notice once it is mailed, so a hand-on retried after a failed question send does not mail it again. Leave the code order as it is: clearing Held before the mail would lose the notice on a failed mail, which is worse than a rare duplicate."
---

The diff makes the change the board entry asks for.
While an answerer works on a run agent's question, the module batches the agent's held-turn notice on the answerer's relay-record entry.
It mails the notice only when the question is handed on to the orch, and drops it on a relayed answer or an answerer ended with no hand-on.
The Root-Cause trailer names the defect the diff removes.
The tests reach the fix: the existing "orch holds nothing while the answerer works" assertion fails on the base once the notice is posted.

### [MEDIUM] Overview omits the hold while an answerer works

**Location:** docs/overview.md:2351

**Issue:** `docs/overview.md:2347-2351` describes the held-turn notices the module batches, and names only the wait after a relayed answer.
The answerer passage at `docs/overview.md:2375-2392` does not mention the notice either.
After this diff a held-turn notice no longer reaches the orch while an answerer works, so a reader of the overview expects mail the orch no longer gets.
The package doc `internal/autonomyengine/doc.go:125-128` carries the new rule; the overview does not.

### [LOW] handOnQuestion's retry-once claim fails on a failed record write

**Location:** internal/autonomyengine/answerer.go:430

**Issue:** `handOnQuestion` mails the batched notice (`answerer.go:441`), then clears `Held` with `putAnswerer` (`answerer.go:444-446`).
When that write fails, the error returns with the notice already posted and `Held` still on disk.
On the next tick `settleAnswerer` reaches `handOnQuestion` again through its `entry.HandOn != ""` branch (`answerer.go:324-326`) and mails the notice a second time.
The comment at `answerer.go:429-430` claims a retry mails it once, which holds only for a failed question send.
The window needs a relay-record write to fail, and the cost is a duplicate line to the orch, so the comment is what needs correcting.

## Rejected

- Batching gated on `autonomy-route` rather than `answerer-start` (focus entry 1, raised as a note by code-scope): at `off` no answerer starts, and for an answerer still in flight after a drop to `off` the notice goes to the orch as at `off`, as `PATTERN-autonomy-module` requires; at `halts` the notice is batched and handed on with the question, since `answerer-start` gives none there (`stopclass/actions.go:371-386`). No level lets the notice reach the orch while an answerer works and lym takes the run's items.
- The batched notice's level and recipient at hand-on (focus entry 3): `mailBatched` dispatches it through `dispatch`, which reads the run post's row at the level now, as the question's forward does, and to the notice's own fallback orch; no mismatch with the question.
- A newer notice during a pending hand-on (focus entry 4): `Held` is cleared before the question is sent, so the older notice already reached the orch; the newer one goes ahead of the retried question, matching the change description's stated design.
- Two questions of one agent under answerers (focus entry 5): the notice drops when the first is answered and the agent resumes on that answer; the second question still reaches the orch on its own hand-on. No held agent is left unseen.
- Removal paths dropping the notice (focus entry 6): a settled question or a run gone settles the question unanswered, which tells the asker and ends its hold; a moved question reaches the orch through creel's fallback.
- Ordering within a tick (focus entry 7): `readMailbox` handles mail in id order, and the question precedes its held-turn notice, so `startAnswerer` records the entry first; a failed start sends both question and notice to the orch.
- Merge danger `two-way` with a new `held` key in the relay record: the key is `omitempty`, the record is tolerant (`state.ReadJSON`), and only this package reads it; an older binary ignores the key and at worst drops a stale notice.
- Test placement (focus entry 8): the new cases are steps of the existing broad test, as the repository's test economy asks; the uncovered timeout hand-on shares `handOnQuestion` with the covered escalate, and the agent's-own-post drop guards nothing critical.
