```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: trace every existing code path that writes, resets or reads the state the record's decisions add or change.

**Paths traced, per decision:**
- D1 `LineOwed`, set by the intake conclusion (`internal/dobbyengine/intake.go:86`) and cleared by `postTriage` (`triage.go:347`): survives. D1 says outright that a held line keeps `LineOwed`.
- D1 deferring when notes enter the seen set, against `advanceTriage`'s held rule (`triage.go:183-192`): breaks. See F3.
- D1 in-flight agent in the state record, across a dobby restart and `handover.go`: survives. `handover.go` touches neither `Piecers` nor `Triage`, and D1 says a restarted dobby concludes the agent.
- D2's keys against the landing's config-change notice (`internal/landingshed/finalize.go:962`): survives. The exclusion is an explicit key list, not a prefix, but D2 already says to leave the keys out "as the piecer's keys are".
- D2's keys against the hub-wide write guard: survives. `beam` is not a hub-wide module.
- D4/D5 release in the same create write, against `applyDraftRule` in the board write path (`board.go:177`): breaks. See F1.
- D5's guard against `checkParkChanges` for a removed parked note: survives. The existing guard refuses a strand that removes a parked entry that is not done.
- D5's guard against `checkTaskCreation`: survives with the named pass. A strand in the prime has no slug and passes anyway.
- D6's settle delivery through `deliversBatched` (`reportflush.go:58-79`) and the report flush's scope (`reportflush.go:83`): breaks. See F2.
- D6's board-write events with the triage strand as actor, against `hubevents.Important` and `callerOf`: survives once `triage` joins `decidingCallers`, as D6 asks.
- D6's conclusion step under an adopt hold (`loop.go:863` against `runTriage`'s `adoptHolds` skip): survives. D6 puts the conclusion in its own step.
- D7's "a cleared skip comes back in the Releasing notes sweep", against `role-autonomy.md`'s sweep: misread. See F4.
- D5 against an orch write that lands first on a listed note: survives. The guard refuses the agent's write on a note that is gone or already a task.

**Findings**

F1. BLOCKING · design · `_lym/discussion/decision-record.md` D4 and D5
- **Summary:** The release that D4 puts in the same write that makes the task cannot happen, and D5 refuses the later write that would release it, so the agent can never release a task.
- **Evidence:** `applyDraftRule` drafts every entry that turns from a note into a task with an empty status, whatever the write's `set_status` said, and skips only the slugs in `released` (`internal/boardengine/draft.go:22-46`). The board write path fills `released` only for a raddle promote (`board.go:160-177`). `TestDraftStatus` pins it with the row "a note upserted to a task with a null status reads draft" (`draft_test.go:61-68`). The merge row that does release seeds a task that already exists (`draft_test.go:112-119`). D5 then refuses "a release of a task the write did not create".

F2. MEDIUM · design · `_lym/discussion/decision-record.md` D6
- **Summary:** D6 routes the triage agent's `lym-settle` through `deliversBatched` "as a piecer's settle does". That function decides by the level of a run slug, and the triage agent has no run.
- **Evidence:** `deliversBatched(slug, class)` reads `d.deps.Report.Level(slug)`. A level that does not read answers the unread column, `off`, where the orch-wake row is `orch`, never `setting` (`internal/dobbyengine/reportflush.go:58-79`). So a slug-less settle never batches. The flush's scope is also "the events of the runs whose board parent is the dobby's worktree" (`reportflush.go:83`). The record does not say which level the settle is judged at, or how a run-less event enters the batched report.

F3. MEDIUM · design · `_lym/discussion/decision-record.md` D1 against D7
- **Summary:** A note the agent skips while still in flight goes into the dobby's held set. Once the orch clears the skip, no line lists the note again, which breaks D7's "comes back on the next line that goes".
- **Evidence:** D1 adds the line's new notes to the seen set only at the conclusion. In the meantime each tick's `advanceTriage` puts a covered note in `Held` when it is not in `Seen` and the last tick read it uncovered (`triage.go:184-190`). A note skipped at tick N is read uncovered at tick N+1, so it is held at tick N+2. `postTriage` never lists a held note (`triage.go:302`), and `Held` drops a note only once it is gone (`triage.go:168`). On an escalate the hand-on line leaves out skipped notes (D6), so such a note never even enters `Seen`.

F4. LOW · design · `_lym/discussion/decision-record.md` D7
- **Summary:** D7 implies that the orch's Releasing notes sweep honours `triage_skip`. Today's sweep reads no skip, so past `beam.triage_wait_h` it takes a note the agent skipped as "not for now" anyway, and the record is silent about it.
- **Evidence:** `contracts/orchrole/role-autonomy.md` mentions `triage_skip` nowhere. Its sweep takes "every note you can build on its own" past the wait (lines 188-197). `role-triage.md:36-37` names the skip only for triage at `full`.

Tool calls:
1. Grepped `role-autonomy.md` for `triage_skip`, `finalize.go` for its excluded beam keys, and read `deliversBatched`. My context lacked the sweep's skip handling, the notice's key list and how a settle is batched.
2. Grepped `handover.go`, `orphan.go`, `leftover.go`, `intake.go` and `state.go` for `Piecers`, `LineOwed`, the triage state and the intake record. My context lacked the restart, handover and `LineOwed` writers.

I created no throwaway repository.
