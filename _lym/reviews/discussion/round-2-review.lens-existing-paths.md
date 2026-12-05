```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every existing code path that writes or reads the state D1, D5 and D6 change.

**Paths traced, per decision**

- **D1**, the agent holds the line and `LineOwed`:
  - `intake.go:86` sets `LineOwed` at an intake conclusion, and `postTriage` clears it at `triage.go:347-351`. D1 keeps it while an agent is in flight. Survives if built as stated.
  - `advanceTriage` drops a merged note from the seen, held and due sets once the note is gone (`triage.go:164-169`). Survives.
  - `triageLineGoes` with owed set after the conclusion (`triage.go:200-218`). Survives.
- **D1/D6**, the seen set at the conclusion against the held rule in `advanceTriage` (`triage.go:183-191`):
  - Skip cleared after a settle or a posted hand-on: the note is in `Seen`, so it is not held. Survives.
  - Skip cleared while the agent is still in flight: **breaks** (F-b).
- **D5**, the released slug against `applyDraftRule` (`draft.go:28-47`) and `stampReleases`/`releases` (`queue.go:81-100`): **breaks** (F-a). The board cannot tell a write that sets a null status from one that leaves the note's status alone.
- **D5**, the create-write allow-list against `MergeTasks` (`store.go:1252-1313`):
  - `issues`, the `priority` refusal, `order`, `released` and `created` (`created` is not in `replayFields`, `replay.go:190-193`). Survive.
  - `triage_skip`, which `normalizeTask` clears on a task (`task.go:369-371`): **breaks** for a kept note whose skip was set after the listing (F-d).
- **D5**, `checkTaskCreation` (`taskguard.go:34`), checked after the draft rule in the write path (`board.go:177-215`). Survives; the guard runs after the release decision, which matches D5's order.
- **D5**, the replay of a local commit runs no draft rule (`doc.go` Draft section). The status replays as a field, so the release survives.
- **D6**, `reportScoped` for an event with no slug (`reportflush.go:195-200`). The beam is the worktree, so the settle is in scope. Survives.
- **D6**, where the settle's delivery level comes from: `deliversBatched` (`reportflush.go:58-78`) against `TriageDeps.Level` (`triage.go:36-37`): **misreads** (F-c).
- **D6**, `hubevents` importance list (`importance.go:27`). D6 adds `triage` beside `piecer`. Survives.

**Findings**

**F-a. BLOCKING, design, `_lym/discussion/decision-record.md:131-133` (D5 release clause; also D4:92, acceptance row :255)**
- **Summary:** D5's "released only by a null status" cannot be built, because a note's status is already nil.
  - A note made a task with no status written ends with the same nil status as one whose write set null.
  - So the board, passing "that task's slug" as released, releases every task the strand creates that carries no status. Tasks in a live project are refused instead.
  - That includes every task the arbiter's added entry says must stay draft, and the acceptance case "a single-note upsert to a draft darn task in a live project passes".
  - The record never says the agent must write an empty-string status to leave a task draft, nor how the board tells a release from a status left alone.
- **Evidence:**
  - `internal/boardengine/draft.go:25-41`: nil means release, and the draft rule depends only on the after status and the loaded kind.
  - `internal/boardengine/draft_test.go:62-68`: the note is seeded with no status, and `"status": nil` gives the same after state as no status key.
  - `internal/boardcli/cli.go:886`: "an empty string on a task gives draft again".
  - `internal/boardengine/queue.go:98-100`: `releases` stamps any created task left queued.

**F-b. LOW, design, `_lym/discussion/decision-record.md:42-43,158-160` (D1/D6 seen set)**
- **Summary:** A note the agent skips, whose skip is then cleared before the agent concludes, is held forever.
  - The next tick reads the note covered and outside `Seen`, and the last tick read it uncovered, so `advanceTriage` puts it in `Held`.
  - `Held` is cleared only when the note is gone, and `postTriage` never lists a held note.
  - D6's claim that a cleared skip comes back on the next line fails on this path.
- **Evidence:** `internal/dobbyengine/triage.go:183-191` (the held rule), `:167-169` (`Held` dropped only for gone notes), `:302` (held notes skipped).

**F-c. MEDIUM, consistency, `_lym/discussion/decision-record.md:154` (D6 settled)**
- **Summary:** D6 calls the settle's delivery level "the line's level, which the dobby read with `Triage.Level`", but these are two different readings.
  - `Triage.Level` reads the level of the dobby's own worktree.
  - A line's level is each note's chain level, which `postTriage` groups by.
  - A line at `full` can come from a dobby whose own level is lower, so the settle would be judged at the wrong level. The level kept should be the level of the line `postTriage` started the agent for.
- **Evidence:** `internal/dobbyengine/triage.go:36-37` (Level is the worktree's own), `:315-329` (lines are grouped by `note.Level`), `internal/dobbyengine/reportflush.go:71-78`.

**F-d. LOW, design, `_lym/discussion/decision-record.md:120-121,134` (D5 create write)**
- **Summary:** D5's create write does not require the kept note's loaded `triage_skip` to be empty, and does not allow the field to change.
  - Making the note a task clears `triage_skip`.
  - So a kept note given a skip after the listing, for example by the operator, is refused with the generic two-write way forward.
  - D4's read step does not tell the agent to leave such a note out.
- **Evidence:** `internal/boardengine/task.go:369-371`; `triage_skip` is a replay field at `internal/boardengine/replay.go` (`TriageSkipKey` row).

**Tool calls**

1. Searched `checkProjectRules` for release rules and `intakeListing` for its wiring: how a role's board reads its record, which the manifest lacked.
2. Searched the writers of `LineOwed` and the deciding roles in `hubevents`: other writers of D1's state, which the manifest lacked.
3. Searched how a `draft` status is written through `boardcli`: the agent's way to leave a task draft, which the manifest lacked.
4. Searched how the piecer strand's agent name is formed: whether a cold strand counts as a run agent for `checkTaskCreation`. The result was inconclusive and no finding rests on it.

No throwaway repository created.
