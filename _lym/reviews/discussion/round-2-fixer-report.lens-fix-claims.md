```yaml
lens: fix-claims
outcome: reported
```

Checked the claims in the fix's changed sentences of decision-record.md and support-log.md against the code at HEAD.

**MEDIUM: D6's "never come due at once" is false for a beam-level change while the dobby is down**
- **Changed text:** "and every unseen bug note created before the last tick that was no bug note on it, so notes filed while the prime or their own chain was below `full` never come due at once."
- **The case:**
  1. The prime stays at `full`.
  2. A note is filed under a beam at `true` while no dobby runs, and the beam then switches to `full`.
  3. The note is created after the last recorded tick, so the last-tick rule does not hold it.
  4. The prime never left `full`, so no new full-since time is stored, and the full-since rule does not hold it either.
  5. On the restart tick the note is a new bug note. If it is older than `beam.triage_wait_h`, it comes due at once.
- **Evidence:** the D6 text itself. The new sentence "A dobby that was down when the prime reached `full` stores its restart tick…" covers only a change at the prime's level, so the general "their own chain" guarantee overstates what the design holds.

**LOW: D9 names the push seam as "the owner writes' push", which is narrower than the function it means**
- **Changed text:** "the owner writes' push in `internal/boardengine/ownerset.go`".
- **Evidence:** `pushOwnerCommit` (internal/boardengine/ownerset.go:397) serves more than owner writes. Its callers are ownerset.go:195 (owner and claim writes), board.go:319 (`writePushed`: `SetStatusPushed`, `SetAheadOf`) and registrysetter.go:192 (machine registration).
- **Fix:** name `pushOwnerCommit` as a stable identifier so the sentence covers every pushed write.

**Claims that hold:**
- `Bolt.CommitWritten` takes the lock again on a new handle: `acquireWriteLock` → `lock.AcquireWriteLock` (internal/fabricengine/bolt.go:52 and the lines after it). The board write section locks the same file: `writeLockFile = fabriclayout.BoardWriteLockFile` (internal/boardengine/sync.go:23).
- `Bolt.Commit` stages the whole tree: its doc comment, bolt.go:35.
- `lock.AcquireWriteLockWithin` exists: internal/lock/lock.go:62.
- "The board pusher's step then reports progress, so its next pass pushes those lines" holds. `coalescePush` loops while the step reports progress (internal/fabricengine/coalesce.go:38-46). The next pass's replay sees only the event commit, which merges by line id and loses nothing, so the loop ends.
- `pushOwnerCommit` runs after `PullThenCommitWritten` has released the write lock (bolt.go:186-193), so a fresh bounded lock there cannot deadlock.
- Bolt's pusher replay fills the same `ReplayOutcome` Lost and Refused fields as the pulls: `replayBoltOntoUpstream` → `replayBolt` → `logReplay` (internal/fabricengine/pushclassified.go:1159-1180).

I created no throwaway repositories.

Tool calls:
1. grep for `writeLockFile`, the board lock constants and `coalescePush`: my context lacked the lock file identity and the pusher's loop semantics.
2. grep for `pushOwnerCommit` callers and the `PullThenCommitWritten` doc: my context lacked the push seam's callers and whether they hold the lock.
