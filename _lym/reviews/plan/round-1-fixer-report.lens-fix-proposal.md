```yaml
lens: fix-proposal
outcome: reported
```

My lens: fix-proposal. I challenged the proposals the fixer carried out, the parent's F1 ruling included.

**[BLOCKING] Card 7, steps 6 and 12 (the F1 recast of the pull): the replay's locks stay held through the warp arm, and the reanchor then deadlocks on the weft write lock.**
- Step 6 takes `lockWeftForReplay` (the push lock and the weft write lock) as the lock of a `PhaseUnderLock` request.
- The overview's shared decision says "a lock held across the reads that follow is the lock of the phase that first needs it."
- `runRule` holds every lock it takes until it returns (`executor.go`: "Every lock taken is held until runRule returns and released in reverse order").
- So both locks stay held through every later warp step: the warp fetch, the reset and `ActionReanchorCommit`.
- Step 12's runner "takes the weft write lock as today" (`pull.go:812` `lock.AcquireWriteLock`). `internal/lock` uses flock (`lock.go:27`), so a second acquisition on a new descriptor blocks against the one this process already holds. The rewrite-plus-replay path hangs.
- Even without the deadlock, holding the push lock across the warp fetch and reset departs from D4. Today `settleUnmovedWeft` releases both locks before the warp arm (`pull.go:390` `defer release()` in that function).
- The card needs the replay's locks taken and released inside the `ActionRecordsReplay` runner, which is the "lock held for one effect alone" case the overview names, not a phase lock.

**[MEDIUM] Overview "Reads that stay readers", card 5's Intent, card 6 step 2 and cards 7 and 8 (the ended-set fields): the F1 ruling is carried out only in part.**
- The ruling (decision-record.md:323) says "No verb keeps its reads and effects in the engine with core judges" and "D2's further phases cover the read-only-when-asked case."
- The fix still has engine readers run the reads that alternate with core judges:
  - `readEndedSet`'s history walk calls `JudgeEndedInHistory` after each commit it reads.
  - `withoutFinalizeEntered` reads the pair status, asks `FinalizeEnteredByPair`, makes the conditional parent read, then asks `FinalizeEnteredByPrime`.
- The justification, that the push retry and origin reconcile share these readers, does not stop the replay and pull flows from asking those reads as phases. A reviewer holding the ruling would raise the same F1 premise against these readers.

**[LOW] Card 8, the heddle subtest moved to `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam` (F10's proposal).**
- The moved body clones from `hub.RecordsBare` and `hub.CodeBare` (`worktreeseam_integration_test.go:332-335`).
- `hub` is built in `TestWorktreeSeam_Events`' parent scope (`hub := hubforge.NewHub(t, ".")`).
- The card does not say the new heddleengine test builds its own origin hub through `internal/hubforge` before it installs the seam, as D13's sequential rule asks. As written, the moved test has no hub to clone.

**[LOW] Card 8, the boltpullfirst subtest at `:448` moved to `TestBoltReplayByEntry` (F15's proposal).**
- The card says the subtest is "driven there through `PullThenCommitWritten` with the same board titles asserted."
- Its body depends on `newBoltFixture`, `f.moveUpstream` and `f.writeOf` (`boltpullfirst_integration_test.go:450-458`), which are helpers of fabricengine's test package that boardengine's external tests cannot reach.
- The card names no replacement for that setup in boardengine.

Tool calls:
- Grepped `internal/lock/lock.go` for its lock primitive, to confirm that flock semantics make the second write-lock acquisition block. My context showed `AcquireWriteLock`'s call site but not its implementation.
