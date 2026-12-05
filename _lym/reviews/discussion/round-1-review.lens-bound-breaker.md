```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound and code claim in `decision-record.md` and broke four claims; a fifth gap is only a missing statement.

**Claims attacked**

| # | Claim | Result |
|---|---|---|
| 1 | D4/D5: one write turns a listed note into a darn task and releases it through `set_status` null | broken |
| 2 | D5 bound: the guard lets through only darn tasks made from listed notes, each released only outside a live project | broken (outsider text on a removed note) |
| 3 | D5: a create write may change only `depends_on`, body, labels, status and project; every other change is refused | broken (merge and kind change touch refused fields on their own) |
| 4 | D6: the settle reaches the orch "as a piecer's settle does", batched while `beam.orch_wake_batched` lists `lym-settle` | broken |
| 5 | D5 bound: a note the orch took first is gone or a task, so the agent's write is refused | held under the lock; the orch's Releasing notes sweep is a second taker the record does not mention |
| 6 | D1: one agent per dobby keeps two agents from bundling the same notes | held (`triage.go:239` filters by `ParentBeam`) |
| 7 | D5: a strand the record does not name writes nothing; a stale or removed record is refused | held (same shape as `intakeguard.go:66-69`) |
| 8 | D5: the `checkTaskCreation` named pass | held; a prime strand's name carries no slug (`agentname.go` doc), so the pass only matters in a beam |
| 9 | D4/D5: a parked note cannot be folded in | held for removed notes too: `checkParkChanges` refuses a strand that removes a parked, not-done entry (`park.go:71-74`) |
| 10 | D5: a skip only over an empty reason | held |
| 11 | D1: a restarted dobby concludes from the state record | held |
| 12 | D2: deadline with usage-limit waits not counted | held (same `agentDeadline` path, `piecer.go:432`) |
| 13 | Constraints: `checkDiscussedPromotion` still applies | held; `covered()` already leaves out a Sketch (`triage.go:75`) |

**Findings**

1. **BLOCKING · design · `decision-record.md` D4, D5 (and the D5 acceptance row "a merge that edits the kept listed note into a released darn task")**
   - Summary: a note turned into a task can't be released in the same write. D5 refuses a later release of a task the write did not create, so the agent can never release anything.
   - Counterexample: `applyDraftRule` runs before the guard. It drafts every new task, including one with a nil status, unless the write passes it in `released`.
   - Only a raddle promote fills `released`.
   - `TestDraftStatus` pins this with the row "a note upserted to a task with a null status reads draft".
   - Its merge row releases only a task that was already a task before the write.
   - The merge then returns success with a draft task. Nothing is refused, so D4's escalate-on-refusal never fires and the report claims a release that did not happen.
   - Evidence: `internal/boardengine/draft.go:28-46`, `internal/boardengine/draft_test.go:62-68` and `:111-119`, `internal/boardengine/board.go:161-177`.

2. **BLOCKING · design · `decision-record.md` D5 create write**
   - Summary: only the kept note is checked for `outsider_text`. A removed note of the listing is not, so a merge can release a darn task that holds an outsider's text.
   - Counterexample: a listed note gains `outsider_text` after the listing is taken, through an intake fold into a note.
   - The agent merges it in. `MergeTasks` carries the mark onto the kept task.
   - No board guard keeps a task with outsider text from release. Only the prompt rule in `role-triage.md:27-28` does.
   - Evidence: `internal/boardengine/store.go:1275` and `:1296-1300`, `internal/boardengine/intake.go:155`, `internal/boardengine/intakeguard.go:155-167`.

3. **MEDIUM · design · `decision-record.md` D5 allow-list**
   - Summary: an ordinary bundle trips the "every other change is refused" rule, because the merge and the kind change alter fields D5 does not allow.
   - Counterexamples:
     - Merging a note that holds `issues` (any intake-imported note) changes the kept task's `issues` through `carriedIssues`.
     - A note with priority high or low must have its priority cleared to become a task, and D5 refuses `priority` changes.
     - A note named in a project's `order` gets that project's order rewritten by `mergeOrders`. That project is outside the listing, and `order` is refused.
   - All three are fields the guard's diff compares.
   - Evidence: `internal/boardengine/store.go:1252`, `internal/boardengine/task.go:382-384`, `internal/boardengine/merge.go:96-115`, `internal/boardengine/replay.go:193-230`.

4. **MEDIUM · design · `decision-record.md` D6 settled**
   - Summary: batched delivery reads the run's level by run slug. A triage settle has no run, so the level never reads and the settle always wakes the orch at once.
   - Counterexample:
     - `deliversBatched` asks `Report.Level(slug)`, wired to `readLevelOrError`, which reads a run's autonomy from the tick's board reading.
     - With no run slug the read fails, `Decide(ActionOrchWake, …, read=false)` answers at the unread column, and the result is never `VerdictSetting`.
   - D6 has to say which level the settle's delivery reads, such as the dobby's own `Triage.Level`.
   - Evidence: `internal/dobbyengine/reportflush.go:58-78`, `internal/beamcli/dobbyevents.go:37-50`, `internal/dobbyengine/piecer.go:486`.

5. **LOW · consistency · `decision-record.md` D1, D7**
   - Summary: a note listed as due goes both to the agent and to the orch's Releasing notes sweep. The record says one agent prevents double bundling but is silent on the orch taking the same notes.
   - Counterexample: a note past `beam.triage_wait_h` is in the agent's listing. Meanwhile `role-autonomy.md` has the orch take any covered note still a note past that age.
   - The orch can bundle it differently, or fold in the agent's fresh draft task, while the agent runs.
   - The write lock prevents double writes, but not two conflicting bundles of the same notes.
   - Evidence: `contracts/orchrole/role-autonomy.md:194-197`, `decision-record.md` D1 Bound.

**Tool calls**
- `internal/boardengine/replay.go` field list and priority clearing: needed to know which fields the guard's diff compares and whether a kind change clears priority.
- `deliversBatched` in `internal/dobbyengine/reportflush.go`: needed the level source of batched delivery, which D6 relies on.
- `internal/boardengine/task.go` `normalizeTask` and the report level wiring: needed to confirm the priority refusal and find which seam reads the level.
- `internal/beamcli/dobbyevents.go` `readLevelOrError`: needed to confirm the level is read per run slug.

No throwaway repositories were created.
