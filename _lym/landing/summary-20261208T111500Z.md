# Landing queue: a run that joins during a young batch gate lands in it

Two runs that reached Finalize on the same parent seconds apart never landed together.
The first took the parent lock, found no one else queued, and started its gate as a batch of one.
The second joined the queue a moment later, saw the lock held, and pre-verified its merge against the old parent tip.
Once the first landed, the parent had moved, so the second gated again under the lock: two full gates instead of one shared gate.

## What changes

- **The leader marks its gate.**
  A batch leader writes a gate mark in the parent's landing queue for each gate it runs, a batch of itself alone included.
  The mark names the runs the gate judges and, while the batch is not full, until when the leader still takes a run that joins.
  The window is the new key `landing.batch_restart_min`, 3 minutes by default; 0 turns the behaviour off.
  The mark is removed when the gate ends, and a mark whose leader process is dead reads as none.
- **A joining run stops a young gate.**
  While the window lasts, the leader reads the queue every five seconds and once at the window's end.
  A live entry with no outcome that is not already in the batch cancels the gate.
  The leader then takes its batch again, now with that run, builds the chain and gates it once.
  This holds for the lone gate of a batch of one and for a chain gate alike.
  A run that stopped a gate once in a locked pass never stops another gate of that pass,
  so a run the rebuilt batch leaves out cannot make the leader restart again and again.
- **The joining run does not gate on its own.**
  Before its pre-verify, a run reads the gate mark.
  When the lock holder's mark names the run, or can still take a joining run, the run skips its pre-verify and waits for the lock.
  The holder's batch lands it, and its own Finalize then finishes as a landed run.

The lead step of the locked pass moves out of `finalize.go` into `finalize_join.go`, with the join watch and the mark reads,
so `finalize.go` shrinks and its file-length ratchet entry drops to its new length.

## Design decisions

- **Restart while young, not a collection window.**
  The issue offered both.
  A collection window before every gate would delay each lone landing by the window even when no run arrives.
  Restarting only when a run does arrive costs nothing in the common case.
  It wastes at most the window's worth of the leader's gate per run that joins.
- **The gate mark lives in the landing queue directory.**
  It is the record both runs already read under the queue's own locking.
  The file is named without the entry suffix, so no version's entry listing reads it as an entry.
  An older binary therefore keeps reading the queue while a newer leader's mark stands, or after a dead leader left one.
- **The poll reuses the batch wait's clock and sleep seams.**
  Production sleeps on a real timer, and tests inject both, so no test waits out the five-second spacing.
- **Not done: pre-verifying onto the holder's head.**
  The issue named, as a lesser fix, gating a waiting run's merge onto the holder's head instead of the old parent tip.
  A run that arrives after the window still pre-verifies against the parent tip as before.
  With the restart in place that case covers only runs arriving minutes into the holder's gate.
- **Bound.**
  A run that skipped its pre-verify because the young gate could take it may still be left out of the rebuilt batch,
  for example when its task head moved.
  It then gates under the lock, as every run did before pre-verify existed.

## Tests

- The landing queue test writes, reads and removes a gate mark, keeps it out of the entry listing,
  and reads a dead leader's mark as none.
- Table tests pin which queued run stops a young gate and when a run leaves its gate to the holder's batch.
- The pre-verify flow test gains a row where the holder's young gate can take the run: the run gates once, under the lock.
- The queue's tier-1 batch flow gains a phase over a real hub.
  A lone leader's gate is stopped by a run that joins while it is young,
  the chain commit is the only gate that runs to its end, and both runs land.
- The config test pins the new key's default and that a value below 0 reads as 0.

## Merge danger

**Door:** two-way
**Blast radius:** landing
