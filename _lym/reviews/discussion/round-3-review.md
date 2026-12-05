---
verdict: BLOCKING
prior:
  - id: F10
    status: outdated
    answer: "The parent's entry Path (c) stands: the arbiter's one-write release is withdrawn says F10 lapses: with no release by the agent there is no release signal for the board to judge. The record text still describes the signal, which F15 removes."
  - id: F11
    status: open
    answer: "The decision text still carries the release and the waits-on-nothing test that the parent's latest entry withdrew, so the alignment F11 asked for now points the other way. F15 carries it with the path-(c) alignment."
  - id: F12
    status: resolved
    answer: "Path (c) stands: the arbiter's one-write release is withdrawn"
  - id: F13
    status: resolved
    answer: "D6's settled bullet now judges delivery at the level of the line postTriage would have posted, kept in the in-flight state, and says Triage.Level is not that level; internal/dobbyengine/triage.go:315-329 holds the per-level loop that makes the line's level its notes' chain level, and D1's start row reads lym only at full."
  - id: F14
    status: resolved
    answer: "D1 and D6's escalate bullet now move the line's new notes out of the held set with the seen-set entry, and the dobbyengine acceptance criterion holds the row for a skip cleared while the agent is in flight; this matches the held rule in advanceTriage (triage.go:183-191)."
findings:
  - id: F15
    severity: BLOCKING
    class: consistency
    location: _lym/discussion/decision-record.md:7
    carries: F11
    summary: "The decision text still has the triage agent release tasks (Goal, D3, D4, D5, Constraints, the boardengine pass row, the stencil criterion, D8), against the parent's latest added entry, under which the agent releases no task and sets no depends_on."
    fix: "Align the text with the entry titled Path (c) stands: the arbiter's one-write release is withdrawn; the agent makes draft darn tasks and the orch's Releasing notes pass, which already takes every draft task (contracts/orchrole/role-autonomy.md, Releasing notes), sets depends_on and releases. Goal line 7: the agent bundles notes into draft darn tasks, or sets triage_skip, and releases nothing. D3 triage-agent-darn row (line 72): a triage agent makes draft darn tasks from its line's notes, releasing none. D4: in the merge bullet (lines 87-90) drop the null-status clause and the clause about a create write that names no status, so the upsert leaves the status unset and the board drafts the task (applyDraftRule drafts a note made a task, internal/boardengine/draft.go:34-45); keep the set-no-depends_on bullet (line 91); delete the release-test bullet (lines 92-93) and the release bullet (lines 95-97), and fold their project clause into the project bullet (line 94) as: the task keeps the kept note's project or a merged note's project, a task in a live project included, for the orch's pass. D5: in the create-write bullet drop status from the fields that may change, delete from line 137 through line 143 (the release clause, the released slug passed to applyDraftRule, the status-signal sentences and the live-project refusal), drop the stampReleases item from the list of changes a merge makes by itself (lines 134-135), and add that the created task's status after the write must be draft, a write leaving another status being refused with the way forward to leave the status unset (checkIntakeStrand runs after applyDraftRule and stampReleases, internal/boardengine/board.go:177-185, so it sees the drafted status); add a release of any task and a depends_on set to the refused list (lines 146-147, which already name a release of a task the write did not create). D5 Bound (lines 151-154): say each task is made draft and with no depends_on, and delete the sentence that the release is a prompt rule the orch overrides. Constraints last bullet (lines 238-241): keep only that the board drafts a note made a task, pinned by TestDraftStatus row a note upserted to a task with a null status reads draft (internal/boardengine/draft_test.go), and delete the sentence that the one-write create and release needs the released slug. Acceptance, boardengine bullet (lines 269-273): replace the first row with a merge that edits the kept listed note in no project into a darn task passing and reading draft, replace the live-project row with a single-note upsert to a darn task in a live project passing and reading draft, and in the refused list replace a create write in a live project that names no status with a release of a task the write made (a status other than draft). Acceptance stencil bullet (line 277): drop the one-write create and release, the status every create write names and the release test; state that every task stays draft. D8 (line 200): drop releases each that waits on nothing from the glossary line. D1 Bound (lines 50-55) already reads the orch's sweep on a draft the agent left and needs no change; after the edits read the whole record once for the word release and for waits on nothing and keep only the orch's releases. Unverified: how a create write that names a non-empty status other than draft reaches checkIntakeStrand, since ApplyPatch in internal/boardengine was not read; the fixer reads it before it words the refusal."
---

### [BLOCKING] The decision text keeps the release the parent withdrew

**Location:** `_lym/discussion/decision-record.md:7`

**Issue:** The parent's latest entry withdraws the arbiter's one-write release and says the writer drops the release from the Goal, D3, D4, D5, the Constraints bullet and the boardengine pass row.
The record as left still has it in each of them, and also in the stencil acceptance bullet and in D8's glossary line.

- Goal line 7 says the agent releases each task that waits on nothing.
- D3's `triage-agent-darn` row (line 72) says the same, and D4 (lines 87-97) writes a null status, the release test and the in-same-write release.
- D5 (lines 137-143, 151-154) lets the agent release, has the board pass a released slug to `applyDraftRule`, and calls the release test a prompt rule the orch overrides.
- The Constraints bullet at lines 238-241 says the one-write create and release needs that released slug.
- The boardengine acceptance bullet has a row where a null status leaves the task released.

Read against the parent's entry, these texts have the plan writer build a board change (a released slug for the triage strand's create write) and a guard clause that the parent's decision makes unnecessary.
The orch's Releasing notes pass already takes every draft task, so path (c) needs only that the agent leave the task draft.

**Focus verdicts this round:**

- The release signal on a create write is moot once the release is dropped.
  Under path (c) the board's own draft rule gives the status: a note loaded as a note has a nil status, so a task made from it with no status written has an empty status after the write, `applyDraftRule` skips only a slug passed as released, and the loaded kind is note, so the rule drafts it (`internal/boardengine/draft.go:34-45`).
  The Board write path passes no released slug except for a raddle promote (`internal/boardengine/board.go:159-177`), so no board change is needed.
  No status value is passed as released or draft, so the live-project draft and a merge-carried project both read as draft with nothing to handle.
- The Goal, D3, D4, D5, Constraints and the boardengine row do not say one release rule yet; F15 is that gap.
  Auto-mode no longer holds a depends_on assumption and Open risks reads `None`, as the entries ask.
- D6's settle level and the cleared skip are sound as written.
  The level is the one `postTriage`'s per-level loop holds for the line (`internal/dobbyengine/triage.go:315-329`), not `TriageDeps.Level` (triage.go:36-37), and a skip cleared in flight leaves the held set at the settle or the posted hand-on, so `advanceTriage`'s held rule (triage.go:183-191) does not strand the note.
  `deliversBatched` exists in `internal/dobbyengine/reportflush.go:58`, so D6's replacement of its `Report.Level(slug)` read names a real site.
