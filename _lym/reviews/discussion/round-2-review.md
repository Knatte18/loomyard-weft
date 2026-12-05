---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:131
    summary: "D5's release path keys on \"a null status\", but a note loaded as a note already has a nil status, so the board cannot tell a create write that releases from one that leaves the task draft; every task the triage strand makes without naming a status is released, or refused in a live project."
    fix: "In D5's create-write bullet (decision-record.md:131-133), state the signal the board judges by: the board passes a task created from a listed note to applyDraftRule as released only when its status after the write is nil, and a status the write sets to the empty string or to draft keeps it draft. In D4 (lines 87-92), have every create write name the task's status: null to release a task the release test allows, and \"\" to leave any other task draft, including a task a merge moves into a live project through the removed note's project (Store.MergeTasks, internal/boardengine/store.go:1258-1262). State that a create write naming no status reads as a release, so the guard refuses it in a live project. In the boardengine acceptance criterion (line 255), make the live-project pass row read: a single-note upsert to a darn task in a live project with status \"\" passes and reads draft; add to the refused list a create write in a live project that names no status. Evidence for the record: a note's loaded status is nil (TestDraftStatus row \"a note upserted to a task with a null status reads draft\", internal/boardengine/draft_test.go:62-68), applyDraftRule reads only the after status and the loaded kind (internal/boardengine/draft.go:34-45), the Board write path sees the store after the mutation and not its payload (internal/boardengine/board.go:159-177), and lym board set-status documents that an empty string on a task gives draft again (internal/boardcli/cli.go:885). Unverified: that ApplyPatch on a note stores a payload status of \"\" as a non-nil empty string rather than nil; the fixer cites it only after reading ApplyPatch in internal/boardengine."
  - id: F11
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:88
    summary: The decision text is not aligned with the arbiter's added entry. D4 still puts depends_on in the upsert and sets it by the module-label rule, D5 lets depends_on change, D3 and the Goal release with no waits-on-nothing test, and the Auto-mode depends_on assumption and the Open risks entry still stand.
    fix: "Apply the alignment the entry titled \"The orch keeps depends_on; the triage agent releases only a task that needs none\" lists. Goal line 7: the agent releases each task that waits on nothing. D3's triage-agent-darn row (line 72): the same. D4 line 88: drop depends_on from the upsert. D4 line 90: replace it with the release test (no running or released task carries one of the task's module labels, and none of its notes waits on another board entry), read from lym board list. D4 line 92: name that test as the release condition. D5 line 121: drop depends_on from the fields that may change. D5 line 137: add a depends_on set to the refused changes. D5's release clause (131-133) and Bound (141): name the test as a prompt rule the orch overrides through the digest. Remove the Auto-mode bullet at line 226 and the Open risks bullet at lines 234-237. Add a create write that sets depends_on to the boardengine refused list (line 256)."
  - id: F12
    severity: BLOCKING
    class: decision
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:193
    summary: "Two added entries settle the release in opposite ways. The parent's entry \"The triage agent leaves its tasks draft; the orch sets depends_on and releases\" drops every release (path c). The arbiter's later entry \"The orch keeps depends_on; the triage agent releases only a task that needs none\" keeps path (a)'s one-write release. Only the parent can withdraw an added entry, so the record holds both."
    fix: "For the parent: choose (1) keep the arbiter's entry and withdraw the path-(c) entry with lym loom decision replace, folding the remaining added entries into D3, D4 and D5; or (2) keep path (c) and withdraw the arbiter's entry's release, after which the writer drops the release from the Goal, D3, D4, D5, the Constraints bullet at lines 218-222 and the boardengine acceptance pass row at line 253, and F10 lapses."
  - id: F13
    severity: LOW
    class: design
    origin: lens:existing-paths
    carries: F4
    location: _lym/discussion/decision-record.md:154
    summary: "D6 judges the settle's delivery at the line's level but names Triage.Level as its source, and Triage.Level reads the dobby's own worktree level, not the level of the line, which postTriage groups by each note's chain level; under a dobby at halts with notes resolving full, the settle is judged at halts and never batched."
    fix: "In D6's settled bullet (decision-record.md:154), replace \"which the dobby read with `Triage.Level` at the start\" with: the level of the line postTriage would have posted, the level its per-level loop holds (internal/dobbyengine/triage.go:315-329), which D1's start condition makes full, kept in the in-flight state. Evidence: TriageDeps.Level reads the beam.autonomy the dobby's own worktree resolves to (internal/dobbyengine/triage.go:36-37)."
  - id: F14
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F5
    location: _lym/discussion/decision-record.md:158
    summary: "A skip cleared while the agent is still in flight leaves the note held for good. D1 adds the line's notes to the seen set only at the conclusion, so on the tick after the clear the note is covered, outside the seen set and was read uncovered by the last tick, and advanceTriage puts it in the held set, which postTriage never lists."
    fix: "In D6's escalate bullet (decision-record.md:158-160) and in D1 (lines 42-43), add that when the line's new notes enter the seen set, at the settle or the posted hand-on, they also leave the held set. Add to the dobbyengine acceptance criterion (line 247): a skip cleared while the agent is in flight lists the note on the next line after the conclusion. Evidence: the held rule in advanceTriage (internal/dobbyengine/triage.go:183-191), the held set dropped only for gone notes (triage.go:167-169), and held notes skipped by postTriage (triage.go:302)."
prior:
  - id: F1
    status: resolved
    answer: Constraints (lines 218-222) states the fact with its TestDraftStatus pin, and D5 (lines 131-133) picks path (a). The release path's remaining defect is new and raised as F10.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "Settled by the added entry \"The orch keeps depends_on; the triage agent releases only a task that needs none\". F11 carries the alignment it asks for, and F12 carries its conflict with the parent's path-(c) entry."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [BLOCKING] The board cannot tell a release from a draft on a note made a task

**Location:** `_lym/discussion/decision-record.md:131`

**Issue:** D5 lets the triage strand release the task it creates "by a null status", and has the board pass that slug to `applyDraftRule` as released.
A note's loaded status is nil, and a write that names no status leaves it nil, exactly as a write that sets null does.
The write path sees only the store after the mutation (`internal/boardengine/board.go:159-177`), and `applyDraftRule` reads only the after status and the loaded kind (`internal/boardengine/draft.go:34-45`).
So the board must pass every task the strand creates with a nil status.
A task D4 means to leave draft is then released when it has no project, which breaks the arbiter entry's release test.
It is refused as a live-project release when it has one, which breaks D4's "leave a task in any other project draft" and the acceptance row at line 255.
That includes a merge that carries a removed note's live project onto the task (`internal/boardengine/store.go:1258-1262`).
The record never says how the agent writes a draft.
`lym board set-status` documents that an empty string on a task gives draft (`internal/boardcli/cli.go:885`), so a nil-versus-empty signal exists for the record to name.
All four lenses reached this independently.

### [BLOCKING] D3, D4, D5, the Goal, Auto-mode and Open risks still follow the pre-arbiter design

**Location:** `_lym/discussion/decision-record.md:88`

**Issue:** The arbiter's entry lists the alignment it asks of the writer, and none of it was made.
D4 still puts `depends_on` in the upsert (line 88) and sets it by the module-label rule (line 90).
D5 still lets `depends_on` change (line 121), and its refused list omits a `depends_on` set (line 137).
D3 (line 72) and the Goal (line 7) release with no waits-on-nothing test.
The Auto-mode bullet at line 226 says the agent sets `depends_on`.
The Open risks entry at lines 234-237 puts a question the added entry already settles; by the rubric that line is dropped.
The plan writer reads all of these as current decisions.

### [BLOCKING] Two added entries settle the release in opposite ways

**Location:** `_lym/discussion/decision-record.md:193`

**Issue:** The parent's entry (line 193) takes F1's path (c): no release by the agent, and D5 "no longer has a release to refuse".
The arbiter's later entry (line 205) keeps path (a) for tasks that wait on nothing.
The Constraints bullet (lines 218-222) and the acceptance pass row (line 253) follow (a).
A writer never edits or removes an added entry, so only the parent can remove the contradiction, with `lym loom decision replace`.
Until then the plan writer gets two binding answers.

### [LOW] D6 names the wrong source for the settle's level

**Location:** `_lym/discussion/decision-record.md:154`

**Issue:** This carries F4.
The F4 fix said to judge the settle at "the line's level, which the dobby read with `Triage.Level`", and the record took that wording.
`TriageDeps.Level` reads the dobby's own worktree level (`internal/dobbyengine/triage.go:36-37`), while `postTriage` posts one line per note chain level (`triage.go:315-329`).
When the two differ, the settle's orch-wake row is asked at the wrong level.
The line's level is `full` by D1's start condition, so the fix keeps that level instead.
Nothing is lost on this path, since the settle still reaches the orch, which is why this is LOW.

### [LOW] A skip cleared during flight leaves the note held

**Location:** `_lym/discussion/decision-record.md:158`

**Issue:** This carries F5.
The escalate fix holds once the hand-on posts.
D1 defers the seen-set entry to the conclusion, though, so a skip cleared before then meets `advanceTriage`'s uncovered-last-tick rule (`internal/dobbyengine/triage.go:183-191`), and the note enters the held set for good.
The orch's sweep past `beam.triage_wait_h` still takes it, which is why this is LOW.

## Rejected

- The kept note gaining a `triage_skip` after the listing, so that the create write is refused with the generic way forward (raised by the interactions, existing-paths and bound-breaker lenses): this is a real narrow case. It is a new finding below BLOCKING, though, and this incremental round raises new findings only at BLOCKING. The agent escalates on the refusal, so no write goes wrong.
- The walkthrough lens's W2 and W3, and the matching MEDIUM and LOW items of the other lenses: kept as the carried F13 and F14, not as new findings.
