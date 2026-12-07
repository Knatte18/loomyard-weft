---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    severity: MEDIUM
    class: decision
    location: internal/autonomyengine/release.go#planReleases
    summary: "D8 asks for the old pass's project rule, under which a task in the project the hub's board rules name for bundled fixes was released on its own. The release drops that exception, so such a task waits for every draft member of that project. The parent's ruling parent-d9d2cd accepts the drop, but no added entry in the decision record records it."
    fix: "Leave the code in place and defer to the run's parent, who has two choices. One is to accept the dropped bundled-fixes exception, as ruling parent-d9d2cd in the record's Rulings section already does, and close this finding against that ruling. The other is to have the board config name the bundled-fixes project in a structured key, so the release can release that project's tasks on their own. The board config holds no such key today, so the fixer cannot build the second choice alone."
prior:
  - id: F1
    status: resolved
    answer: "relayRecord.Held now keeps a heldHalt per slug and halt key with HoldOwed and LineOwed. The entry is written before the hold, and retryHeld, a Tick step, pays what stays owed. holdHeldRound reports true only once the hold stands, so a failed hold gives the item its row's frame. TestModule_HoldsARoundTheTableHoldsAtFull pins one failed hold retried by the next tick and one ownership refusal not retried."
  - id: F2
    status: resolved
    answer: "planReleases' waitsOn maps a project to its member tasks and projects and every other entry to its depends_on, as boardengine's Dependencies.waitsOn does. The waiter/grp/member rows pin it."
  - id: F3
    status: resolved
    answer: release re-reads the board and writes the fresh depends_on plus the planned slugs it lacks. The follower row pins the kept typed edge.
  - id: F4
    status: resolved
    answer: "The rebuttal holds: release adds an edge only to a slug that runs or stands released on the fresh reading, or is a member of the unit. A dropped release leaves its task draft, so no later unit names it. The dangling/after rows pin it."
  - id: F5
    status: resolved
    answer: "TriageState.SweptAt maps each swept note to TriageAgentState.Started, sweepCandidates takes it again once beam.triage_wait_h has passed, and the test ticks past the wait and sees research-note swept again."
  - id: F6
    status: resolved
    answer: board-policy.md's Under full exception and its curation line now give bundling to the triage agent and release and depends_on to lym.
  - id: F7
    status: open
    answer: "No entry was added to the decision record, so no added entry's title settles it. The record's Rulings section holds parent-d9d2cd, which accepts the dropped exception. The finding is carried as F1 for the parent to close against that ruling."
  - id: F8
    status: resolved
    answer: "summary.md's Merge danger now reads Door one-way and Blast radius hub."
  - id: F9
    status: resolved
    answer: "The dangling row, whose depends_on names a slug the board lacks, is refused, stays draft, and records one drop event over two ticks."
  - id: F10
    status: resolved
    answer: "release reads the parks with boardengine.NewParks before writing, and the depends_on writes carry a why opening 'depends_on for the release of'."
  - id: F11
    status: resolved
    answer: heldRoundReading returns the EscalationFacts read error, and holdHeldRound then holds nothing. The orch's fallback in role-autonomy.md covers the unheld round.
  - id: F12
    status: resolved
    answer: autonomy-kind-triage.md covers sweep lines and motif drafts, and says the tasks get no depends_on and are not released.
  - id: F13
    status: resolved
    answer: The glossary's triage agent entry names sweep lines and motif drafts.
  - id: F14
    status: resolved
    answer: "The triage agent stencil reports a note needing a project or profile wide as waits, and keeps the escalation for one needing the view across runs."
  - id: F15
    status: resolved
    answer: "The rebuttal holds: the SettleUnanswered branch is gone, and a held run's question keeps its row's instruction, since its asker still waits for the answer."
  - id: F16
    status: resolved
    answer: "The settle: operator branch takes HeldRound's note when the round reads as held, and falls back to the halt key otherwise."
  - id: F17
    status: resolved
    answer: The BeamTemplateTriageAgent doc comment names sweep lines and darn or motif drafts.
---

Every prior finding but F7 is resolved, and this incremental round turned up no new BLOCKING defect on a changed hunk.

### [MEDIUM] The dropped bundled-fixes exception awaits the parent's close

**Location:** internal/autonomyengine/release.go#planReleases

**Issue:** This carries F7.
A task in the bundled-fixes project is released only through its project.
Ruling parent-d9d2cd accepts that, but the decision record holds no added entry that settles it, so the finding stays open for the parent to close.
`lym gate test --tier 1 ./internal/autonomyengine ./internal/arbiterstop` passed: 96 tests, none failed.

## Focus verdicts

- **Held rounds (`held.go`, `relayRecord.Held`):** yes, in the paths the directive names.
  A failed hold or held line stays owed, and `retryHeld` pays it each tick.
  After a crash between the first `putHeld` and the hold, the entry reads `HoldOwed`, so the next tick holds the run.
  An escalated halt's line goes out with the first attempt, and a settle: operator halt's knock-off is posted by `dobbyengine/knockoff.go` whether or not a pause covers the run.
  A failed hold returns false, so the orch gets the row's frame and the fallback in role-autonomy.md.
- **Release (`planReleases`, `reaches`, `release`, `releaseDrafts`):** the cycle model matches the board's `Dependencies.waitsOn`, with projects reaching their members.
  It is more cautious than the board, since it also follows edges to done entries.
  `release` keeps edges other writers added, because it appends to the fresh `DependsOn`.
  It names no dropped or parked task, because it keeps a slug only if the fresh reading shows it running, released or in the unit.
  An edge added between the plan's reading and the write can still close a cycle the plan did not see.
  The board then refuses the write and the release is dropped, as D5 asks.
- **Sweep (`markTriageListed`, `sweepCandidates`):** a note left waiting, or one whose skip the orch clears after a sweep, is swept again once `beam.triage_wait_h` has passed since that sweep's start.
  That key is at least 1 and 24 by default.
  A parked or skipped note never enters `SweptAt`, so once unparked or unskipped it is swept on the next tick that finds no agent in flight.
  A covered note is swept only once it is `beam.triage_wait_h` old.
- **Ownership texts:** board-policy.md, glossary.md, autonomy-kind-triage.md, the triage-agent template and role-autonomy.md agree under full.
  The triage agent bundles notes into draft darn or motif tasks.
  lym sets `depends_on` and releases.
  The orch bundles only the notes of a line the agent hands on, and sets no `depends_on` and releases nothing.

## Rejected

- `retryHeld` retries an owed settle: operator hold without reading the halt again.
  Only escalated holds are read again.
  If a hold keeps failing until the operator has settled the halt and resumed the run, a later retry holds a run that has moved on.
  That hold carries a stale note and no new line.
  This is MEDIUM at most, below this incremental round's bar for a new finding.
  The parent may want it filed as a board note: before retrying such a hold, read the run's current halt key and drop the entry when the key differs.
- `Module.Hand` returns `ErrNoOrchStrand` before `dispatch`, so `holdHeldRound` never runs while no orch strand is recorded.
  A held escalated round then gets neither the hold nor its `[operator] held` line until an orch is recorded and the notice is handed again.
  This is MEDIUM at most, and the hunk that causes it was not changed in this round's fixes.
- autonomy-kind-triage.md now says "since lym does both" whatever the level.
  At halts a triage item gets the operator frame, where lym releases nothing.
  The sentence has no effect there, since the operator frame gives the orch no steps, so this is NIT.
- When the second `putHeld` fails after a hold succeeded, the next tick holds again and posts the held line again.
  `HoldRun` is idempotent on an entry that already stands, so the only cost is a duplicate Slack line. This is LOW.
- The comments on `beam.triage_wait_h` in `internal/dobbyengine/template.yaml` and `config.go` still say the orch reads its own worktree's value.
  The orch no longer acts on it, and the comments do not mention the sweep's re-list interval.
  This is LOW, and neither file is in this round's changes list.
