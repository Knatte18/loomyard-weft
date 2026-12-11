---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-sessions.md:8
    summary: The diff fixes the study's filed fault orch-usage-limit-lost-on-save but leaves the study's preamble outcome and its index entry unchanged, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-sessions.md, in the yaml preamble's `outcome` (lines 8-11), add `orch-usage-limit-lost-on-save` to the list of fixed faults, keeping the closing clause that the other filed faults are not yet acted on and keeping `status: open`. Make the same addition to the `Outcome:` line of the bug-hunt-sessions entry in docs/research/README.md (line 65), so the two outcomes stay word for word alike."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/orchengine/watcher.go:360
    summary: The rewritten comment says nothing of the tick's state is kept after a restart, but the failed-restart path in restartOnTurnEnd saves this tick's state with WatcherExit.
    fix: "Replace the comment at internal/orchengine/watcher.go:360 with: `// A restart rebinds the state to a new strand or ends the watcher, so the cursor stays and nothing is saved after it.` This keeps the old, true claim (nothing saved after the restart; restart.go:87-88 saves inside it) and states that the cursor does not move."
---

### [BLOCKING] The bug-hunt study's outcome is not updated for the fault this diff fixes

**Location:** `docs/research/bug-hunt-sessions.md:8`, and the matching index entry at `docs/research/README.md:65`

**Issue:** `docs/research/bug-hunt-sessions.md:55` files `orch-usage-limit-lost-on-save`, the fault this diff fixes.
The study's preamble `outcome` (lines 8-11) and its index entry's `Outcome:` line (README.md:65) still list only eight earlier slugs as fixed and say the other filed faults are not yet acted on.
PATTERN-research-preamble's rule (pattern/PATTERN-research-preamble.md:18) requires a change that acts on a study to update its preamble and index entry in the same change.
The merge base's own fix `9194b2a7d` did so for its fault.
A violation of a listed constraint is BLOCKING under this round's instructions.

### [LOW] The restart comment overstates what is not kept

**Location:** `internal/orchengine/watcher.go:360`

**Issue:** The diff changed the comment to "nothing of this tick's state, its cursor included, is kept".
On a failed restart, `restartOnTurnEnd` sets `st.WatcherExit` and calls `w.save(st)` (restart.go:87-88).
That saves this tick's `st`, with the stored context reading and any compaction baseline the tick set.
The old wording, "nothing ... is saved after it", was true of that path; the new one is not.

## Holistic review

The code change matches the board entry exactly: `w.cursor = next` moved from before the in-memory commit to after the `readingChanged` save (watcher.go:375).
Each focus entry was driven:

- **Re-running the first pass.**
  `ContextTokens`, `UsageLimit` and `CompactedSince` are reads.
  `w.compactedAt` and `w.newest` are set again to the same values, since the baseline on disk did not move.
  `w.seen` is untouched, because `readingChanged` is true only in idle (watcher.go:309) and idle skips `w.seen` (watcher.go:349).
  `w.newestRead` and `UsageLimitAt` take the retry tick's time, one poll later; that delays a trigger and starts nothing early.
  The log lines repeat.
- **SwitchAccountOnLimit and RefusedResume twice.**
  `SwitchAccount` keeps a block already stored for a later time (claudeengine/accountswitch.go:22), and its pick answers false again unless an account freed up, when a restart is right.
  `RefusedResume` only reads the events file.
  A restart that ran returns before the save on both old and new code, so no limit is lost or doubled.
- **The restarted=true paths.**
  A failed restart ends the watcher.
  A followed restart rebinds the strand, and `initCursor` resets the cursor on the next tick.
  A dropped restart with the same strand comes only from an unlisted strand (orchcli/watch.go:249), which the next tick's presence check reads as down, ending the watcher.
  So no tick re-asks for a restart in a loop.
  The changed comment is F2.
- **Every path to persistence.**
  Error returns before watcher.go:342 already left the cursor unmoved.
  `errStrandReplaced` from the save leaves the cursor unmoved, and the next tick rebinds it.
  The saves before the events read (`recordSessionID`, `initCursor`) hold no state built from events.
  Later saves come after the events' state is already on disk, and they read `w.cursor` after its new assignment.
  The comment at watcher.go:342 is true of the code below it.
- **The new test.**
  On the failing tick, `ownerTick` saves nothing with no owner told, `initCursor` is skipped, `recordSessionID` saves nothing for an empty session id, and the lock file exists from `newWatchEnv`.
  So the save at watcher.go:371 is the call that fails.
  On the old code the third tick reads no events and `UsageLimitAt` stays zero, so the test fails without the change.

The `Root-Cause:` trailer names the defect at the changed line.
The merge danger call, two-way with blast radius orchengine, fits a change to in-memory ordering only.

## Rejected

- code-correctness L2, `w.newestRead` set again on the retry, against its "first read" field doc: the field is reset on every event read (watcher.go:348), and a later time only delays the idle grace by one poll after a failed save. No behaviour relies on it.
- code-scope reported no findings.
