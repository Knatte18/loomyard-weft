```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a Goal point or an added entry of the decision record, and each of those to the changes that build it.

**Per change**

- **C1** `agentname.RoleTriage` (`internal/agentname/agentname.go:61-62`). Traces to: Goal Takes (D2's role clause) and Exports.
- **C2** `lymdirs.TriageRecordName` (`internal/lymdirs/dirs.go:126-128`) and `hubgeom.TriageRecordPath` (`internal/hubgeom/dobbygeom.go:96-113`). Traces to: Goal Exports.
- **C3** `boardengine.TriageRecord` with JSON keys `strand` and `listing`, plus `ReadTriageRecord` (`triageguard.go`). Traces to: Goal Exports.
- **C4** `Config.TriageListing`, the `Board.triageListing` field and the wiring in `New` (`config.go`, `board.go`). Traces to: the Goal's guard shape, where the record is "handed in through `boardengine.Config` as `IntakeListing` is".
- **C5** `checkTriageStrand` and its judge and refusal helpers (`triageguard.go`), called in `boardCriticalSectionRollingBack` after `applyDraftRule` and `stampReleases` (`board.go:182-196`). Traces to: Goal Takes D5, Goal Delivers, and the two added entries that stand: "leaves its tasks draft" and "refuses a removed note carrying outsider_text".
- **C6** `checkTaskCreation` gains the `triageStrand` parameter (`taskguard.go:36-37`), and `board.go:224` passes it. Traces to: Goal Delivers.
- **C7** The pure `mergedOrder` pulled out of `Store.mergeOrders` (`merge.go:94-123`). Forced by C5: the guard has to accept exactly the merge's own order rewrite, which D5 names as `Store.mergeOrders`. `MergeTasks` now calls the same function, so it is not unrequested scope.
- **C8** `boardcli/cli.go:213-224` matches the triage role and loads the record. Traces to: the Goal's "`internal/boardcli/cli.go` matching the strand's role and loading the record as it does for intake".
- **C9** `boardcli/runsettings.go`: `refuseRunSettingsCaller` now passes a triage-role session, and `triageStrandSlug` is added. Forced by C5 and D5's create write, which must leave the task with profile light or solid. `refuseRunSettingsCaller` runs on any profile, run_settings or account change (`runsettings.go:95-103`). Without the bypass it refuses every slug-carrying session that is not an orch, so no create write could pass. The board guard still refuses run_settings and account changes.
- **C10** Doc updates in `boardengine/doc.go`, `boardcli/doc.go` and the `board.go` critical-section doc. Forced by C4, C5, C8 and C9.
- **C11** `TestTriageStrandGuard` and the new `TestTaskCreationGuard` row. Forced by C5 and C6.

**Per decision**

- **Goal Takes: D5 whole, bar the record write.** Built by C3, C5, C6 and C7. One gap, the depends_on Bound: see finding F1.
- **Goal Takes: D2 role constant.** Built by C1.
- **Goal guard shape** (intake shape, after the draft rule and the release stamp, a Config reader, CLI role matching). Built by C4, C5 and C8.
- **Goal: `checkDiscussedPromotion` still applies to the triage strand.** Built by leaving it unchanged: it still runs at `board.go:218` after the triage guard, with no strand exemption.
- **Goal: `store.go` may only shrink; the guard gets its own file.** Built: the diff does not touch `store.go` (per the diff stat), and the guard lives in `triageguard.go`.
- **Goal Delivers.** Built by C5 and C6.
- **Goal Exports.** Built by C1, C2 and C3.
- **Added (parent): tasks stay draft; the orch sets depends_on and releases.** Built by C5: a non-draft status is refused and a depends_on change is refused. Not fully built for a note that already carries depends_on; see F1.
- **Added (parent): a create write refuses a removed note carrying outsider_text.** Built by C5 (`judgeTriageRemove` and the `task.OutsiderText` check in `judgeTriageCreate`).
- **Added (arbiter): the one-write release.** Withdrawn by the next entry. Nothing builds it, which is correct.
- **Added (parent): path (c) stands.** Built by C5: no release path is allowed.

**Findings**

- **F1.** Severity MEDIUM, class `scope`, location `internal/boardengine/triageguard.go:302-326` (`judgeTriageChange` / `judgeTriageCreate`).
  - Summary: the guard passes a create write whose task carries the listed note's own `depends_on`. D5's Bound says the guard lets through only darn tasks that are "each draft and with no `depends_on`", and the parent's entry says the agent's tasks carry no depends_on, which the orch sets.
  - Mechanism: `changedFields` only reports fields that changed. A note loaded with a non-empty `depends_on` keeps it when it becomes a task, so the field never shows up and the guard never sees it.
  - Notes can carry depends_on: only a project is barred from it (`internal/boardengine/task.go:442-452`).
  - The change description confirms the behaviour: "A note's own `depends_on` carries onto its task unchanged".
  - Fix: in `judgeTriageCreate`, refuse a created task whose `DependsOn` is non-empty, whatever the note held. The way forward is to leave the note out and report it `waits`, or to clear depends_on first.

No change lacks a trace. The Goal's Delivers clause says an unnamed strand's refusal names "the two writes", while D5 says it gets "the way forward to end the strand". The code follows D5, which the Goal takes whole. That is a wording conflict inside the answer key, not a diff finding.

Tool calls:
1. Grepped for the `refuseRunSettingsCaller` call sites and `DependsOn` rules in `task.go` and `store.go`, to judge whether C9 is forced and whether a note can carry depends_on. The manifest held neither.
2. Read `task.go:440-452` and `runsettings.go:95-106`, to confirm that only projects are barred from depends_on and that the run-settings check fires on any profile change.

I created no throwaway repositories.
