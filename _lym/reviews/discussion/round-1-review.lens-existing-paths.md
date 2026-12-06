```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that each decision's state meets.

**Paths traced, per decision**

- D3 reroute against creel's chase clock (`chase.go:56`, `isChaseable` needs a strand holder): **breaks**. A question the module program holds is never chased.
- D3 reroute against the open-question reading (`chase.go:49` `isOpenQuestion`, `sweep.go:196`, `verbs.go:1089` `OpenQuestions`, then `beamcli/dobbydeps.go:1050-1058` `Questions`, then `dobbyengine/knockoff.go:537` `readQuestionStalls`): **breaks**.
- D3 and D4 forward to a down orch against `sweep.go` `waitsForHubOrch`: **survives**. The forward waits under the orch's name.
- D1 and D4 forwards against the topic supersede (`dobbydeps.go:94` run-notice topic, `:101` gate-hold topic, `verbs.go:275` `supersedeLocked`): **breaks**. The record does not say whether forwards keep the tags.
- D1 and D4 forwards against teardown's `DropRun` (`orchcli/runmail.go:29`, `verbs.go:1541`, which drops by `Run` tag): **breaks**. The record does not say whether forwards carry the run tag.
- D4 quoting and D5's level-free orch against the level stamp: **breaks**. The stamp comes from `orchcli/notify.go:87,95,100-106` `WithRunAutonomy` and `StampAutonomy`, `dobbydeps.go:161`, `dobbytriage.go:40` and `dobbyintake.go:49`, plus `sheddriver/stopidentity.go:325` `settle:`.
- D1 in-process hand-off against the Orch seam's `ErrNoOrchStrand` contract (`knockoff.go:605`, `piecer.go:582-592`): **breaks**. The record is silent on it.
- D10 hold against the knock-off's paused-run handling (`knockoff.go:290`, `holdKnockOffs` at `:409-425`, `liftStall` at `:431`, `openPosts` at `:441`): **breaks**. Its claim that "the knock-off stands" is no longer true.
- D5 `RenderRoleFile` cleanup and the launch pointer: **survives** as the record states it. I traced no further.
- D12 level per item against `dobbydeps` `Level: autonomy.readLevelOrError`: **survives**.

**Findings**

1. **BLOCKING, design, D3 (`_lym/discussion/decision-record.md` D3, and the chase fact in Constraints).** A rerouted question loses both its chase and its knock-off.
   - Creel chases only a message a strand holds (`internal/creelengine/chase.go:53-57`), and it counts an open question only while a strand holds it (`chase.go:46-50`).
   - `OpenQuestions` (`verbs.go:1086-1094`) therefore never lists a question the module holds. The dobby's `Questions` seam (`internal/beamcli/dobbydeps.go:1050-1058`) and `readQuestionStalls` (`internal/dobbyengine/knockoff.go:537`) never see it.
   - The module's forward is signed by a program, so `isOpenQuestionOfThisHub` (`sweep.go:196-197`) excludes it as well.
   - D3's "the chase of a rerouted question reaches the module" and "the knock-off … still sees the question" are both false. A question to a module that is live but stuck, or to an orch that never answers, reaches the operator by no path.

2. **MEDIUM, design, D4 and D1.** The forward does not say whether it carries the original's topic and run tags, and both existing paths read them.
   - Run notices and gate holds are posted with `Topic` and `Run` tags (`internal/beamcli/dobbydeps.go:94,101`). A newer notice supersedes the unread older one (`creelengine/verbs.go:275` `supersedeLocked`).
   - A pair's teardown drops a gone run's unread mail by its `Run` tag (`internal/orchcli/runmail.go:29`, `creelengine/verbs.go:1535-1566`).
   - The module's own post carries neither tag unless the record says so. The orch would then keep stale run notices, and notices about torn-down runs, that today's paths remove.

3. **MEDIUM, design, D4 and D5.** The orch still reads the level inside every quoted message.
   - Run notices and dobby lines are stamped `; autonomy: <level>` (`internal/orchcli/notify.go:87,95,100-106`, `internal/beamcli/dobbydeps.go:161`, `dobbytriage.go:40`, `dobbyintake.go:49`).
   - Halt lines carry `settle: orch|operator` (`internal/sheddriver/stopidentity.go:325`).
   - D4 quotes the original message as it stands, and D5 removes only the launch pointer's level line. The stamped level therefore still reaches the orch in each quoted message, which works against "the orch behaves the same at every level". The record is silent on the stamp.

4. **MEDIUM, design, D1.** Taking the dobby's lines in process changes a contract that existing code reads.
   - The dobby's Orch and `RunNotices.Post` seams return `ErrNoOrchStrand` when no orch strand is recorded.
   - The knock-off reads that error when it marks a stall chased at `full` (`internal/dobbyengine/knockoff.go:605`). The piecer reads it in its hand-on (`piecer.go:582-592`).
   - Once the seam hands the line to the module, it always succeeds, so the chase is marked done whether or not the module's later mail finds an orch. The record does not say what the seam returns now.

5. **MEDIUM, design, D10.** The module's own hold silences the knock-off D10 relies on.
   - The knock-off marks a paused run's stalls held and leaves out their posts, so their reminders stop (`internal/dobbyengine/knockoff.go:290`, `holdKnockOffs` at `:406-425`, `openPosts` at `:439-441`).
   - A stall already chased stays held after the hold lifts (`liftStall` at `:429-431`).
   - For a `settle: operator` halt D10 posts no held line, so after its hold the operator gets no reminder of the round. "The knock-off already stands" covers only the one post already sent.

Tool calls:
- Read `knockoff.go`'s hold and paused-run handling and grepped `ErrNoOrchStrand` users: the manifest held neither the knock-off internals nor that error contract.
- Grepped the level stamp's readers, topic tags and `DropRun` users: the manifest held no reader of the stamp or the tags.
- Read `DropRun`, `runmail.go`, the knock-off's operator lines, `piecer.go`'s line sending and `knockoff.go` 596-612: these confirmed the tag semantics and the seam error use.

I created no throwaway repository.
