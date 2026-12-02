---
verdict: BLOCKING
findings:
  - id: F17
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:131
    summary: D5's per-strand outsider mark fails open, since a read that prints issue text while its write of the verdict into the intake record fails leaves the record without the untrusted issue, so the strand's next upsert writes outsider text unmarked into a note automatic triage takes.
    fix: "In D5, after \"Each read the strand makes writes its verdicts into the intake record\", add: a read from an intake strand, `lym board intake list` and `lym board intake import` alike, writes its verdicts into the intake record before it prints any issue text or writes the board, and a read whose verdict write fails prints no issue text and writes nothing, naming a retry as the way forward. Add one row to the D5 acceptance bullet: a `lym board intake list --full` from a strand whose intake record cannot be written prints no issue text."
  - id: F18
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F4
    location: _lym/discussion/decision-record.md:155
    summary: "D6's hold rule holds only notes that were no bug note on the last tick, so a note filed under a beam at `full` while the prime sat below `full` (a bug note on every tick by its own chain) and a note filed while the dobby was down are not held when the prime reaches `full`; they are listed new, those older than `beam.triage_wait_h` come due at once, and the backlog turns into released tasks."
    fix: "In D6, keep the existing rule and add a prime-level one: the dobby records in its state record the prime's resolved `beam.autonomy` at each tick, and on the first tick at which it reads the prime at `full` after a recorded tick at a lower level, or with no recorded level, it stores that tick's time as the full-since time; on every triage tick it puts in the held set each unseen bug note created before the full-since time. Name the dobby-down case in D6: notes filed while no dobby ran are created before the full-since time and so held. Add to the D1-D6 acceptance bullet one row: a bug note under a beam at `full`, created while the prime sat at `true`, is held when the prime switches to `full`."
  - id: F19
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F8
    location: _lym/discussion/decision-record.md:240
    summary: "D9 writes loss events only for a pull boardengine runs (`writePushed`, the owner set), but the commonest replay of a local board write is the board pusher's push-rejection replay (`syncBoard` → `Bolt.Push` → `retryBoltPush`, internal/fabricengine/pushclassified.go:1117), and the dobby's `pullBolt` (internal/beamcli/dobbydeps.go:1056) replays too; both only log in `logReplay`, so a lost release or promotion still reads as done, against support-log.md:43's claim."
    fix: "In D9's replay-loss bullet, have fabric return the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` as it does from the pulls; `syncBoard` in internal/boardengine/sync.go appends one event per change after the push returns and its locks are released, under a fresh board lock with D8's bounded wait, and `pullBolt` in internal/beamcli/dobbydeps.go does the same after its pull returns. Keep the sentence that other pulls only log, naming them as the pulls outside boardengine and beamcli. Unverified: that `retryBoltPush`'s replay fills the same `ReplayOutcome` Lost and Refused fields the pull's does; only `logReplay` (internal/fabricengine/bolt.go:506) and `retryBoltPush`'s call to `replayBoltOntoUpstream` were read."
  - id: F20
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F9
    location: _lym/discussion/decision-record.md:210
    summary: "D8's claim that a pulled board write meets no dirty event file it did not leave is false: the write section leaves its line uncommitted after it releases the lock, so a landing's `SetStatusPushed` in another process meets it when origin moved the event file (now moved by every event-only commit), and is refused `BoltSkipDirty`; the commit-in-hold for other appends also rests on a fabric seam that does not exist, since `Bolt.CommitWritten` re-takes the lock unbounded on a new flock handle and `Bolt.Commit` stages the whole tree."
    fix: "In D8, make every append commit its own line before it releases the board lock: the write section commits the event file alone after its save and render, and every other caller does so in its bounded hold. Name the fabric seam this needs: a `fabricengine` Bolt verb that commits a given path list under a board write lock the caller already holds, with no lock of its own, and state that `Bolt.CommitWritten` and `Bolt.Commit` are not used for it. Replace the sentence \"so an event line stays uncommitted only beside the board write it records, and a pulled board write meets no dirty event file that write did not leave\" with: no event line stays uncommitted past the lock hold that wrote it, bar a failed commit, which logs and starts the Bolt pusher. Unverified: the cost of a git commit inside every board write section; only `commitDirty` (internal/boardengine/sync.go:70) and `CommitWritten` (internal/fabricengine/bolt.go:52) were read."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: open
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [BLOCKING] The per-strand outsider mark fails open when the verdict write fails

**Location:** `_lym/discussion/decision-record.md:131` (D5)

**Issue:** D5 makes the mark per strand, judged from the verdicts the intake record holds at write time, and says each read writes its verdicts into the record.
It refuses a write only when the trust read itself fails.
It does not order the verdict write before the read prints the text, and does not say what happens when that write fails.
So `lym board intake list --full` can print an outsider comment and then fail to record the issue as untrusted, for example on the record's lock.
The strand's next upsert then reads a record with no untrusted issue and writes the outsider text unmarked, and D6 lists that note for automatic triage.
That is the same outcome round 1's F1 was BLOCKING for, reached through the fix's own new step.
The bound-breaker lens filed this as LOW.
It is raised here at BLOCKING because it bypasses the one guard between outsider text and an unattended task.

### [MEDIUM] Bug notes under a `full` beam, or filed while the dobby was down, escape the held set

**Location:** `_lym/discussion/decision-record.md:155` (D6)

**Issue:** The bug-note test resolves each note's own chain, and the hold rule keys on "no bug note on the last tick".
A note under a beam already at `full` passes the bug-note test on every tick while the prime is at `true`, so it is never held.
A note filed while no dobby ran is created after the last recorded tick, so it is not held either.
Either way, the backlog D6's rationale guards against becomes new and due notes when the prime switches to `full`.
Three lenses found this.
It carries F4 at F4's severity, the most a carry allows.

### [MEDIUM] Loss events miss the board pusher's replay and the dobby's pull

**Location:** `_lym/discussion/decision-record.md:240` (D9)

**Issue:** The F8 fix covered only the pulls boardengine runs.
The board's own background pusher replays local commits whenever a push is rejected, and the dobby pulls the Bolt on its ticks.
Both callers sit above fabric and could append, yet D9 leaves them logging only.
So the loss most likely to happen still records nothing.
Three lenses found this.

### [MEDIUM] Event lines stay dirty past their lock hold, and the commit-in-hold has no fabric verb

**Location:** `_lym/discussion/decision-record.md:210` (D8)

**Issue:** The write section's line waits for the detached pusher's `commitDirty`.
Origin's event file now moves with every event-only commit from any machine, so a pulled write that fast-forwards or replays over that file is refused as dirty more often than today.
For the other appends, no Bolt verb commits a scoped path under a lock the caller already holds.
`CommitWritten` would block on the caller's own flock, and `Commit` stages the whole tree.
This merges the bound-breaker, walkthrough and existing-paths reports on D8, and carries F9.

## Rejected

- interactions 2, walkthrough 3 (D3 starts an agent for an open issue the board already records): a real MEDIUM gap, but this incremental round raises new findings only at BLOCKING; it costs one idle agent per interval and harms no record.
- interactions 3 (D1's "never carried" sentence vs D5's record verdicts): LOW wording; below the incremental round's bar.
- interactions 4 (no event for `lym board intake start`): LOW; below the incremental round's bar.
- interactions 5 (no lock order between the intake record and the board lock): LOW; the bounded wait drops a line and never deadlocks; below the incremental round's bar.
- interactions 6 (no stored deadline in the intake record): LOW; the record is a plan-level field list mirroring `TidyState`; below the incremental round's bar.
- existing-paths 3 (a config event appended inside the hub-wide `CommitWritten` closure): LOW placement detail for the plan; below the incremental round's bar.
- existing-paths 4 (an event line left by a rolled-back write): LOW; below the incremental round's bar.
- bound-breaker 5 (creel's program stamp is wider than D7's bound says): LOW; an orch pane's claim is the orch acting on its own line, and lym's identity rules bind every program sender alike; below the incremental round's bar.
- bound-breaker 1 at BLOCKING: kept as F18 at MEDIUM, since a carry of F4 may not raise its severity.
