```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checked that every next step the fix introduced can be carried out from the state it names and makes progress.

**MEDIUM — D3, the sentence "Creel reports that settle to the module through the `CREEL` sender notice a program that has read receives"**
- **Summary:** creel only logs a failure to post that notice and never retries it. If the notice is lost, the module never settles the original, so the asker's hold has no bound.
- **Evidence:** `internal/creelengine/chase.go:256-258`. `settleUnansweredLocked` journals the settle first. When `noticeUnansweredLocked` fails, it only runs `logger.Warn("creel chase: could not post the unanswered notice", ...)` and "never undoes the record".
- **Why the hold has no bound:** after a lost notice the forward stays settled and the original stays held by the module's program. Under D3's sweep the module marks the original every tick, so the sweep never moves it. Under the new `isOpenQuestion` rule, `AwaitsReply` holds the asker's turn end until the asker is removed. This is the gap F18 raised, now reached through a failed notice.
- **A trigger that holds:** the module reads the forward's own state each tick through the relay record, for example through creel's log or `OpenQuestions` outcome for the forward id. It would treat the notice only as a prompt to look sooner.
- **Second point:** the notice's body is free prose: `"Message #%d to %s %s; way forward: ..."` (`chase.go:285`). The module would have to parse the forward id out of that text. The record names no structured field to read it from.

**LOW — D6, "The module takes each listed slug once: at `full` it prunes that task's notes, and at any level it then drops the slug from the list."**
- **Summary:** the text gives no way forward for a prune that fails, for example when the board write is refused or the board is unreadable. As written, the slug is dropped anyway and the note is never pruned.
- **Evidence:** the changed D6 text says the slug is taken once and then dropped. Nothing says the slug stays listed until its prune succeeds.

**Checked and found sound:**
- The chase-line rule can be carried out. The question chase line carries the original id (`internal/dobbyengine/knockoff.go:668`, `the question #%d from %s`). The module can match that id against its relay record.
- The notice reaches a program sender that has read (`chase.go:274`), so the module does receive it when the post succeeds.

No throwaway repositories were created.

Tool calls:
1. Grepped creel for how the unanswered notice is posted, and `knockoff.go` for the question id in the chase line. My context lacked how the notice is built and what the chase line says.
2. Read `internal/creelengine/chase.go:225-262` (`settleUnansweredLocked`). My context lacked how a notice failure is handled.
3. Read `noticeUnansweredLocked` (`chase.go:266-291`). My context lacked the notice's recipient rule and its body.
