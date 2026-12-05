---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:81
    summary: "D4's one-write create and release rests on a false premise: the board drafts a task made from a note even when the same write sets a null status, and D5 refuses any later release, so the triage agent can never release a task."
    fix: "Rewrite D4 (the create-write bullet and the release bullet), D5 (the create write's release clause and the refusal of a release of a task the write did not create) and the first pass row of the boardengine acceptance criterion around one chosen release path. In D4 or Constraints, state the observed fact and its pin: `applyDraftRule` in internal/boardengine/draft.go drafts every entry loaded as a note that a write leaves a task with an empty status, and `TestDraftStatus` in internal/boardengine/draft_test.go pins it with the row \"a note upserted to a task with a null status reads draft\"; the row \"a merge whose set_status sets null releases a task\" seeds a task that already exists. Then pick one path. (a) A board change: the triage strand's create write that sets a null status on the task it creates passes that slug to `applyDraftRule` as released, as a raddle promote does in `Board` write path (internal/boardengine/board.go:161-177), for that strand only; D5 states that bound. (b) A second write: D5 lets the strand release a draft darn task whose slug the triage record lists as one it created, and the dobby or the guard records that slug. Under this path, state who writes the record, since the agent writes only its report. (c) The agent leaves every task draft and the orch releases it, which also fits the Open risks reading that the orch keeps `depends_on`. Under (c), drop the triage-agent-darn row's release from D3's text and the release from the Goal. Update the boardengine acceptance row to the chosen path's outcome."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:111
    summary: D5's create write checks only the kept note for outsider_text, so a merge that folds in a listed note that gained outsider_text after the listing yields a task carrying the outsider mark that the agent may release; no board guard keeps such a task from release.
    fix: "In D5's create-write bullet, add that every note the write removes must be loaded without outsider_text, as the kept note must, and that a write whose created task carries outsider_text is refused, with the way forward to leave the bundle a note. Extend D5's Bound to say no released task carries outsider text. Add to the boardengine acceptance criterion's refused list: a merge that removes a listed note carrying outsider_text. Evidence for the record: `Store.MergeTasks` sets OutsiderText on the kept entry when any removed entry carries it (internal/boardengine/store.go:1275, 1296-1300), and an intake fold marks an existing note (internal/boardengine/intake.go:155)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:112
    summary: D5's allow-list refuses fields an ordinary bundle changes on its own, so common creates are refused. A merge carries the removed notes' issues onto the kept task, a note with priority high or low must have it cleared to become a task, and a merge rewrites a project's order that names a removed slug.
    fix: "In D5's create-write bullet, allow the field changes a merge and a kind change make by themselves: the task's `issues` grown by the removed notes' issues, its `priority` cleared, and the `order` of a project that named a removed listed slug rewritten to name the kept slug in its place. State each with its source: `Store.carriedIssues` (internal/boardengine/store.go:1252), the task-priority refusal in internal/boardengine/task.go:382-384, and `Store.mergeOrders` (internal/boardengine/merge.go:96-115). Unverified: whether the guard's field diff also compares `created`, which `Store.oldestCreated` may move. Check `replayFields` in internal/boardengine/replay.go and allow it too if it is compared. Add one pass row to the boardengine acceptance criterion: a merge of a prioritised listed note that holds issues and is named in a project's order."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:133
    summary: "D6 sends the settle \"as a piecer's settle does\", but `deliversBatched` judges the orch-wake row at the level of a run slug, and a triage settle has no run, so the level never reads and the settle is never batched whatever beam.orch_wake_batched lists."
    fix: "In D6's settled bullet, name the level the settle's delivery is judged at: the line's level, which the dobby read with `Triage.Level` when it started the agent and keeps in the in-flight state. Have the delivery decision ask `stopclass.Decide(stopclass.ActionOrchWake, ...)` with that level in place of `Report.Level(slug)` (internal/dobbyengine/reportflush.go:58-78). Also state how a run-less batched event falls in the report flush's scope. site not found — the flush's scope is worded as the events of the runs whose board parent is the dobby's worktree, and how it treats an event with no slug was not read. Add to the dobbyengine acceptance criterion: a settled report while beam.orch_wake_batched lists lym-settle records a batched event and posts no line."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:134
    summary: "On an escalate, a note the agent skipped never enters the seen set. Once the orch clears the skip, `advanceTriage` puts the note in the held set, which no line ever lists, so D7's claim that it comes back on the next line that goes is false on that path."
    fix: "In D6's escalate bullet, add that when the hand-on posts, every note the line marked new enters the seen set, the ones the agent skipped included, as on a settle. Then a cleared skip finds the note seen and not held, and `postTriage` lists it on the next line that goes. Evidence: `advanceTriage` holds a covered note outside the seen set that the last tick read uncovered (internal/dobbyengine/triage.go:184-190), and `postTriage` skips held notes (triage.go:302). Add to the dobbyengine acceptance criterion: after an escalate whose agent skipped a note, a cleared skip lists that note on the next line."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:181
    summary: "The Open risks question is a real parent decision: the entry's operator decisions keep \"overlap and depends_on\" with the orch, its Idea has the agent release tasks, and D4 sets depends_on and releases. F1's release mechanics bear on the choice."
    fix: "For the parent: choose (1) keep D4, with the agent setting depends_on by the module-label rule and releasing, and the orch overriding through the digest; or (2) the agent makes draft darn tasks with no depends_on and the orch sets depends_on and releases them in its Releasing notes pass. Note for the parent that F1's path (c) is the same mechanism as choice (2). The writer then aligns D4, D5, the Goal and the Auto-mode assumption on depends_on with the choice."
  - id: F7
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:150
    summary: "D7 implies the orch's Releasing notes sweep leaves a skipped note until its skip is cleared, but contracts/orchrole/role-autonomy.md's sweep reads no triage_skip. Past beam.triage_wait_h it takes a note the agent marked \"not for now\" anyway, which defeats the skip the operator asked for."
    fix: "Add to D7's role-autonomy.md bullet that the Releasing notes sweep leaves a note whose triage_skip holds a reason, until the reason is cleared. Reword D7's role-triage.md override so a cleared skip brings the note back on the next line that goes, or in the sweep past beam.triage_wait_h. Add to the D7 Review acceptance bullet that role-autonomy.md's sweep leaves a skipped note."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:47
    summary: "D1's Bound says one agent per dobby keeps two agents from bundling the same notes, but the orch's Releasing notes sweep takes the same due notes past beam.triage_wait_h while the agent runs, and the record names no rule for that second taker."
    fix: "Add to D1's Bound that the orch's sweep may take a listed note while the agent runs. Name what settles the race: the board's write lock, and D5's rule that the note must be loaded as a note, refuse the later write, and the agent reports that note `gone`. Alternatively, add to D7's role-autonomy.md bullet that the sweep leaves a note the dobby's in-flight triage agent lists. Under that path, name where the orch reads that listing."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:177
    summary: "The Auto-mode assumption that the 100k launch cap was set for Haiku workers cites no source, so every later round has to look the fact up again."
    fix: "Append the pin to the assumption: commit a90c39829 (\"Cap the piecer session's context at its launch\") states that \"Haiku workers are to stay under 100k tokens of context\", and `piecerContextCap` in internal/dobbyengine/piecer.go is the cap it set."
---

### [BLOCKING] One-write create and release cannot release

**Location:** `_lym/discussion/decision-record.md:81` (D4), with D5 at line 114 and the boardengine acceptance row at line 198.

**Issue:** D4 has `lym board merge` make the kept note a darn task and release it with `set_status` null in the same write.
The board write path runs `applyDraftRule` after the store mutation (`internal/boardengine/board.go:177`).
For an entry loaded as a note, the rule sets `draft` on any empty status, and only a slug in `released` is spared, which only a raddle promote fills (`board.go:161-168`, `draft.go:28-46`).
`TestDraftStatus` pins this with the row "a note upserted to a task with a null status reads draft" (`draft_test.go:61-68`).
The merge row that releases seeds a task that already exists (`draft_test.go:111-119`).
The write succeeds with a draft task, so D4's escalate-on-refusal never fires.
D5 then refuses the second write that would release it.
Every lens reached this finding.

### [BLOCKING] Outsider text passes through a removed note

**Location:** `_lym/discussion/decision-record.md:111` (D5 create write).

**Issue:** D5 requires the kept note to be loaded without `outsider_text`, but it asks nothing of the notes the merge removes.
A listed note can gain the mark after the listing, through an intake fold.
`Store.MergeTasks` carries the mark onto the kept task (`store.go:1275`, `1296-1300`).
No board guard keeps an outsider-marked task from release, so D5's Bound fails, and the outsider-text check is left to the prompt rule alone.
Found by the handler and the bound-breaker lens.

### [MEDIUM] D5's allow-list refuses ordinary bundles

**Location:** `_lym/discussion/decision-record.md:112` (D5 create write).

**Issue:** Under "every other change is refused", a merge of a note holding issues changes `issues`, a prioritised note cannot become a task without its `priority` cleared (`task.go:382-384`), and `mergeOrders` rewrites a project's `order` outside the listing.
A common bundle is refused, and the agent escalates it.

### [MEDIUM] The settle's batching reads a run level that does not exist

**Location:** `_lym/discussion/decision-record.md:133` (D6 settled).

**Issue:** `deliversBatched` asks `Report.Level(slug)` and answers the orch-wake row at the unread column when that read fails (`reportflush.go:58-78`).
A triage settle has no run slug, so the settle always wakes the orch, contrary to D6's "in the `[dobby report]` mail while `beam.orch_wake_batched` lists `lym-settle`".
Found by the existing-paths, walkthrough and bound-breaker lenses.

### [MEDIUM] A cleared skip after an escalate is held forever

**Location:** `_lym/discussion/decision-record.md:134` (D6 escalate), against D7 at line 150.

**Issue:** D6 re-renders the hand-on over the notes `covered()` still selects, which leaves the skipped note out of the seen set.
After the orch clears the skip, `advanceTriage` holds the note as read uncovered on the last tick (`triage.go:188-190`), and `postTriage` never lists a held note (`triage.go:302`).
D7 promises that the note comes back on the next line that goes.
Found by the existing-paths and walkthrough lenses.

### [MEDIUM] Who sets depends_on and releases is the parent's call

**Location:** `_lym/discussion/decision-record.md:181` (Open risks).

**Issue:** The entry's operator decisions say the orch keeps "overlap and `depends_on`", while its Idea has the agent "bundle and release darn tasks".
The writer cannot settle that contradiction inside the entry, so it is a real `decision` and not a choice for the writer.
The writer's recommended reading may stand.
F1's mechanics bear on the choice: under the conforming reading, the release problem goes away.

### [LOW] The orch's sweep ignores triage_skip

**Location:** `_lym/discussion/decision-record.md:150` (D7).

**Issue:** `contracts/orchrole/role-autonomy.md` never mentions `triage_skip`.
Its sweep takes every note it can build past `beam.triage_wait_h`, so a note the agent skipped as "not for now" is built anyway.

### [LOW] The orch's sweep is a second taker of due notes

**Location:** `_lym/discussion/decision-record.md:47` (D1 Bound).

**Issue:** A due note sits in the agent's listing and also falls under the orch's sweep past `beam.triage_wait_h`.
The write lock serialises their writes, but the record names no rule for two takers of one note.

### [LOW] The 100k-cap assumption is unpinned

**Location:** `_lym/discussion/decision-record.md:177` (Auto-mode assumptions).

**Issue:** The claim is true. Commit `a90c39829`'s message says Haiku workers stay under 100k tokens, and `piecerContextCap` holds the cap.
The record does not cite either.

## Focus verdicts with no finding

- D2 and the Scope's Config line: `beam` is a per-worktree module (`internal/dobbyengine/config.go` `ConfigSpec`, no `HubWide`), so `beam.triage_agent` and `beam.triage_agent_timeout_min` are keys a task session may write.
  Adding the `triage` role to `internal/agentconfig/template.yaml` changes code, as the piecer's landing `1946d5254` did, and is no hub-wide config write.
  No Decision hands the run a hub-wide config write.
- Acceptance criteria: each Decision is named, and each test bullet names its tier, package and intent.
  The stopclass, hubevents and config bullets name behaviours that an existing table test's rows can hold, as the discussion spec allows, and none asks for a test per case.
- Goal and Decisions: no Decision edits this task's own board entry, files a follow-up task or promotes a note.
- The `checkTaskCreation` pass: a prime strand's name carries no slug, so the pass only matters for a beam's dobby.
  That is harmless, and the bound is stated.

## Rejected

- No fork finding was rejected. The duplicates of F1, F4 and F5 across lenses are merged into one finding each.
