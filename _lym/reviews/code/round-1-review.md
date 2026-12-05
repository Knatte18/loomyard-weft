---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/orchsettles.go#settleTimeOf
    summary: "An orch settle time runs to the next history entry's entryStamp, its LastAt or else its At, which is when that next step's verdict was recorded. Every settle time therefore includes the whole run time of the step that followed the settle, plus any folded repeats, which inflates the per-class median and the over-chase count."
    fix: "In internal/reportengine/orchsettles.go, stop calling entryStamp in settleTimeOf. Add an unexported helper in the same file, movedOnAt(entry shedengine.HistoryEntry) (time.Time, bool). It returns entry.StartedAt parsed with time.RFC3339 in UTC when StartedAt is non-empty, and otherwise entry.At parsed the same way, never LastAt. Use it for the first non-Run-Shed entry after the stop. StartedAt is the exported string field documented at internal/shedengine/status.go:87-90 as the time the producer call began, and orchsettles.go already imports shedengine. Update settleTimeOf's doc comment to say the settle ends when the next entry's call began, or at its recorded time for an entry no producer call wrote. In the internal/reportengine/weeks_test.go row 'orch settles tally the hand-backs…', give the entries after each stop a StartedAt earlier than their At, and assert medians computed from those StartedAt values as literals. Unverified: that the changed row fails against the current entryStamp-based code; the fixer must check that it does."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/hubevents/importance.go#importantKinds
    summary: "Important marks every settle and triage event important whatever its actor. The loom and batten drivers record a KindSettle hub event for every settle record, with the record's settler as the actor (loomcli/drivewiring.go:247-251, battencli/drive.go:267-271, sheddriver/settle.go:48-55): go-rule resteps, verify-retries, busy-exits, running-exits, moves and plain hand-backs. The dobby's [dobby triage] mail is KindTriage. digest.md and --important therefore fill with the progress lines and routine mail the D8 added entry says to leave out. That entry keeps only knock-offs, landings, releases, holds, and the calls of the arbiter, tackler, piecer, orch and operator."
    fix: "In internal/hubevents/importance.go, remove KindSettle and KindTriage from importantKinds, leaving KindSeverePost, KindLanding and KindRunStart. Their events then fall to the deciding-actor rule. A settle whose actor is a strand or bare role of the operator, orch, arbiter, tackler or piecer stays important: tendercli and loomcli settles carry ActorFromEnv, and driver settles carry the bare settler label `tackler` or `arbiter`, which callerOf matches. A settle by `go-rule` or `parent`, and the dobby's triage event, become routine. A lym-settle class event stays important through the class case. Update every text that lists settles and triages as always important to the new rule: importantKinds' comment and Important's doc comment, the Importance section of internal/hubevents/doc.go, the --important flag text and the Long help in internal/reportcli/digest.go, and the Important events bullets of _lym/landing/summary.md. In TestImportant in internal/hubevents/hubevents_test.go, add rows asserting a KindSettle by `go-rule` is false, a KindSettle by `tackler` is true and a KindTriage by `ly:DOBBY` is false; keep ASettleIsImportant, whose actor ly:orch stays important."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-triage.md:5
    summary: "The orch's triage stencil still says a [dobby triage] line lists only notes holding a type label beam.triage_types names (lines 5 and 18). At full, the diff also covers bug, enhancement and feature notes whatever beam.triage_types names, and leaves out a note whose triage_skip holds a reason (internal/dobbyengine/triage.go covered). contracts/orchrole/orch-role.md:42 and README.md:68 describe beam.triage_types as the type labels triage covers, with no full exception."
    fix: "In contracts/orchrole/role-triage.md, reword line 5 so a line lists open notes holding a type label beam.triage_types names, and at full also bug, enhancement and feature notes, leaving out a note whose triage_skip holds a reason. Reword line 18 so the type label is the one triage covered it by. In contracts/orchrole/orch-role.md:42 and README.md:68, add that at full triage also covers bug, enhancement and feature notes whatever the key holds."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/orchrole/role-triage.md:22
    summary: "The operator's added entry 'Notes full autonomy skips, and who keeps the overview' says an agent that assesses a note may set the skip flag with its reason, and that the orch reads a digest it may override. The orch is the one assessor of notes at full until full-triage-agent lands, yet no orch stencil tells it that it may set triage_skip through lym board upsert on a note it leaves, or that it reads digest.md or lym report digest --important. Without that wording no session ever sets the flag, and triage at full keeps reassessing the same notes, against the entry's Delivers."
    fix: "In the 'A line stamped full' section of contracts/orchrole/role-triage.md, add a bullet. A note the orch leaves out of every bundle because it needs much manual input from the operator, or is not for now, gets its reason set with lym board upsert '{\"slug\":\"<slug>\",\"triage_skip\":\"<reason>\"}', so triage at full leaves it out until the flag is cleared with an empty reason. In the same file, or in contracts/orchrole/orch-role.md where the orch's overview across runs is described, add a line that the orch reads digest.md in the Bolt root, or lym report digest --important, for the calls the arbiter, tackler and piecer took, and may override them."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-hub-events.md:34
    summary: "The PATTERN-hub-events background still says an append commits the record file alone, and its Replay section says nothing of digest.md. The diff now commits digest.md with the record (hubevents/record.go commit) and has the hubevents replayer claim and re-render it (hubevents/replayer.go Claims and Apply). The entry's one-line text in PATTERN.md still holds, so only the background is stale."
    fix: "In pattern/PATTERN-hub-events.md, Under the board's write lock section, change 'commits the record file alone' to say the append commits the record file and digest.md, the rendered day of important events, alone. In the Replay and retention section, add that hubevents.Replayer also claims digest.md and renders it again from the merged record in place of the commit's copy."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubevents/replayer.go:73
    summary: "Replayer.Apply returns an error when digest.md does not write, after the merged record is already written. fabricengine's runByEntryApply then fails the whole by-entry replay of the Bolt commit (fabricengine/replay.go:733-736), so a derived file blocks the record's push. The append path logs the same failure and goes on (hubevents/record.go write)."
    fix: "In internal/hubevents/replayer.go Apply, replace the returned error on writeDigestFile with a logger.Warn naming the Bolt dir and the error, matching record.go's write, and return the empty ReplayResult as on success. The next append or replay renders the file again. Update Apply's doc comment to say a digest that does not write is logged and fails nothing. hubevents already imports the logger package, since record.go uses logger.Warn."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/orchsettles.go#computeOrchSettles
    summary: "Two parent hand-back records that name one stop, the same history index in the same source, each count as a separate orch settle and are each timed to the same next entry. A re-stop folded into one stuck entry produces such a pair. The Settled count rises, and the earlier record's time spans both stops."
    fix: "In computeOrchSettles, per source, keep one hand-back per stop index, the index settleTimeOf derives from HistoryIndex or StopKey.HistoryLength-1. Use the record with the latest At, the hand-back the orch last received before the stop moved on. Count and time only those. Add a second hand-back at an existing index to the weeks_test.go orch-settles row, and keep the expected Settled count unchanged as a literal."
---

### [BLOCKING] Orch settle time runs to the end of the next step, not to the settle

**Location:** `internal/reportengine/orchsettles.go#settleTimeOf`
**Issue:** `settleTimeOf` stamps the settle with `entryStamp(later)`.
That stamp is `LastAt` when set, else `At`, and `At` is "the RFC 3339 UTC time the call's verdict was recorded" (`internal/shedengine/status.go:85-86`).
The next entry after a hand-back is the step the run went on with, so its verdict time comes after that step ran.
The moment the orch moved the stop on is that entry's `StartedAt` (`status.go:87-90`).
The median and the count over `beam.halt_chase_min` both come out too high, by a step's whole run time.
The new test row does not catch this, because `entryAt` sets only `At`.

### [BLOCKING] Every driver settle and triage mail is marked important

**Location:** `internal/hubevents/importance.go#importantKinds`
**Issue:** `importantKinds` holds `KindSettle` and `KindTriage`, so the actor is never consulted for either.
Each settle record a loom or batten driver appends becomes a `KindSettle` event whose actor is the settler (`go-rule`, `parent`, `tackler`, `arbiter`).
The go-rule settles are lym's mechanical resteps, verify retries and exits.
The `[dobby triage]` event is a routine mail.
The D8 added entry keeps knock-offs, landings, releases, holds, and the calls of the arbiter, tackler, piecer, orch and operator.
It leaves out chases, progress lines, routine replies and config noise.
digest.md, the operator's short list after a night away, would be dominated by driver resteps.

### [MEDIUM] Triage wording in the orch stencils and README is stale at full

**Location:** `contracts/orchrole/role-triage.md:5`
**Issue:** The stencil's lines 5 and 18, `orch-role.md:42` and `README.md:68` still say triage covers the types `beam.triage_types` names.
At `full`, `NoteView.covered` now also takes bug, enhancement and feature notes, and leaves a flagged note out.

### [MEDIUM] No orch wording to set the skip flag or read the digest

**Location:** `contracts/orchrole/role-triage.md:22`
**Issue:** The operator's added entry lets the agent assessing a note set the flag with its reason, and has the orch read the digest it may override.
Until full-triage-agent lands, the orch is that agent, but nothing in its role files names `triage_skip` or the digest.
The flag would be read by the dobby and set by no one.

### [MEDIUM] PATTERN-hub-events background still says the record is committed alone

**Location:** `pattern/PATTERN-hub-events.md:34`
**Issue:** The background states that an append commits the record file alone, while `Recorder.commit` now passes `[]string{FileRel, DigestFileRel}`.
The replayer also claims and renders `digest.md`, and the Replay section does not say so.

### [LOW] A digest write failure fails the whole Bolt replay

**Location:** `internal/hubevents/replayer.go:73`
**Issue:** After the merged record is written, a failed `writeDigestFile` returns an error from `Apply`, which fails the by-entry replay.
The append path treats the same failure as logged-only.

### [LOW] Repeated hand-backs at one stop count twice

**Location:** `internal/reportengine/orchsettles.go#computeOrchSettles`
**Issue:** The loop counts every parent hand-back record, with no grouping by the stop's history index.
Two records for one folded stop add two settles, each timed to the same next entry.

## Rejected

- code-correctness F5, convergence failing on an invalid prime beam config: an invalid beam config already stops the prime's dobby, and the error names the read. Refusing a report over it is honest and no defect.
- code-tests LOW, the redundant one-wake-one-batched row in `digest_test.go`: it is the acceptance criterion's named test and a row in the same table, not a separate narrow test.
- code-scope LOW, digest.md not rendered by the README render path: the entry's checkable parts all hold. The file is mechanical, rendered on every append and on replay, committed with the record, written by no agent and not by the flush. Appends from the dobby and the drivers reach `hubevents` without a board render, so the board's render path would not cover every append anyway.
- Handler: `beam.halt_chase_min` read from the prime worktree rather than the run's own. Only the record's Decisions section names the run's own worktree, and that section is the writer's claim. The amended Goal names no worktree.
- Handler: the window anchored at the record's newest event instead of the wall clock. "Last 24 hours rolling" holds while events flow, and the anchor keeps the file a function of the record, so two machines render the same file.
