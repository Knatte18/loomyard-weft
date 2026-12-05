```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step on one concrete case against the code in context.

**Decision list (case used → purpose met or not)**
- **D1**, a line at `full` with three fresh bug notes: the agent starts, the notes stay unseen, `LineOwed` holds, and a later line is held while the agent is in flight → met.
- **D2**, `beam.triage_agent` read at start and resolved as `beam.piecer` is; `beam` is a per-worktree module → met.
- **D3**, three rows `none`/`none`/`lym`, unread answering `off`; `darn-from-triage` stays `orch`, so `covered()` and `triageLine`'s ask are unchanged → met.
- **D4**, a due bundle of two notes in no project, made by `lym board merge` with `set_status` null → **not met**: the task ends draft.
- **D5**, the same merge, then a second `set-status` null to release → **not met**: the guard refuses it as "a release of a task the write did not create".
- **D6 escalate**, the agent skips note N3 and escalates; the re-rendered hand-on posts; later the orch clears N3's skip → **not met** for D7's promise (finding 3).
- **D6 settled**, a `lym-settle` event, batched while `beam.orch_wake_batched` lists it → **doubtful**: the level read is keyed on a run slug (finding 2).
- **D7, D8**: prose only. D7's override path is covered in finding 3.

**Findings**

1. **BLOCKING · design** · `_lym/discussion/decision-record.md` D4 (one-write create), D5 (release rule)
   - **Summary:** the release in the write that makes the task never happens, so the agent can release no task.
   - **Steps:**
     - `MergeTasks` upserts the kept note as kind `task` and then runs `SetStatus(nil)` (`internal/boardengine/store.go:1284`, `1315-1318`).
     - Back in the write path, `applyDraftRule(loaded, store.tasks, released)` runs with `released` filled only for a raddle promote (`internal/boardengine/board.go:161-177`).
     - For an entry loaded as a note, the rule sets `StatusDraft` whenever the status is empty (`internal/boardengine/draft.go:33-45`).
     - `TestDraftStatus` pins it with the row "a note upserted to a task with a null status reads draft" (`internal/boardengine/draft_test.go:61-68`). The merge row that does release, "a merge whose set_status sets null releases a task", seeds an existing task, not a note (`draft_test.go:111-119`).
   - **End state:** a draft task. The triage guard runs after the draft rule (`board.go:185`), so it never sees a release.
   - **What follows:**
     - The only remaining release is a second `set-status` write.
     - D5 refuses that write as "a release of a task the write did not create".
     - D4's escalation rule ("when a write it needs is refused") then hands every releasable bundle to the orch.
     - So D1's purpose, not waking the orch, fails for every line that makes a task.
   - **Unpinned fact:** the record states the one-write create-and-release as fact without citing any test or command for it.

2. **LOW · design** · `_lym/discussion/decision-record.md` D6 (settled path)
   - **Summary:** the record says the settle reaches the orch "as a piecer's settle does" through `deliversBatched`, but that function judges the level of a run slug, and a triage settle has none.
   - **Evidence:**
     - `deliversBatched(slug, class)` decides through `d.deps.Report.Level(slug)` and `stopclass.Decide(ActionOrchWake, level, read)` (`internal/dobbyengine/reportflush.go:58-78`).
     - The piecer passes `piecer.Slug` (`internal/dobbyengine/piecer.go:486`).
   - **Effect:** D6 does not say which slug or level a slugless triage settle is judged by. If the level read fails, the row answers its unread column, `off`. The settle is then never batched whatever `beam.orch_wake_batched` lists, and always wakes the orch as a `[dobby triage-agent]` line.
   - **Not verified:** whether the hub wiring's `Report.Level` refuses an empty slug.

3. **LOW · consistency** · `_lym/discussion/decision-record.md` D7 (`role-triage.md` override), against D1 and D6
   - **Summary:** on the hand-on path, a note the agent skipped and the orch later clears never comes back on a line, though D7 says it does.
   - **Steps:**
     - D6 re-renders the hand-on over the notes `covered()` still selects, which leaves out the skipped N3. N3 is not marked new, so it never enters `Seen` (D1).
     - The skipped note is read but not covered on later ticks.
     - After the orch clears the skip, `advanceTriage` puts N3 in `Held`, because the last tick read it and did not cover it (`internal/dobbyengine/triage.go:188-190`).
     - `postTriage` never lists a held note (`triage.go:302`).
   - **Effect:** N3 returns only through the orch's Releasing notes sweep after `beam.triage_wait_h`, not "on the next line that goes" as D7 states. On the settled path N3 does enter `Seen`, so it is not held and does come back on a later line. The two paths differ.

**Tool calls**
- `deliversBatched` in `internal/dobbyengine/reportflush.go`: to learn what the settle's batching keys on, which the piecer reading did not show.
- `reportFlush` scope and `Report.Level` wiring in `internal/beamcli/dobbydeps.go`: to see how an event with no slug is scoped and whether the level reader takes an empty slug.
- The `RunWatch` block of `internal/beamcli/dobbydeps.go`: an attempt to find the `Report.Level` wiring, which landed on `RunWatch` instead.
- A grep for the `Report` deps and `taskSettingChain` in `internal/beamcli/dobbydeps.go`: to find the report level reader's chain lookup; it stayed inconclusive.

I created no throwaway repositories.
