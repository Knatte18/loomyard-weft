```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. What the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **Behaviour: a run agent's new note with no `project` key goes into the run's project**
   - `UpsertTaskReporting`, `UpsertTask`, `UpsertTasksBatch`, `MergeTasks`: covered.
   - `SetDeps`, `PromoteTo`: pass no payloads and add no note. Covered.
   - `FileFrontTask`: files a task, not a note. Not affected.
   - `UpsertTaskWithRecord`: refuses a run agent. Not affected.
   - `ImportIssue`: takes `boardCriticalSection`, so it bypasses placement. The intake runs only in the prime's dobby (`docs/overview.md`, triage section).
   - Triage strand: `judgeTriageChange` refuses any new entry outside its listing, so placement changes no verdict (`triageguard.go`). Not affected.
   - Relay and autonomy programs: `agentname.Parse` refuses their upper-case names. Not affected.
   - `boardNoteFiler`: the board carries no strand name, so the rule does not reach it. It sets the task's project itself (`drivewiring.go:188-196`).
   - `retro` and `rewrite`: file tasks. Not affected.
   - Replay: carries `project` as a merged field (`replay.go:209`). Covered.
   - **Study that recommended this change: not covered, finding 1.**
2. **`hubRunSlug` split out of `stampFiledBy`**
   - Only caller and its doc: covered.
   - **`Config.HubShortname` doc: not covered, finding 3.**
3. **`WriteReport.ProjectNotice`, `UpsertResult.ProjectNotice`, and the `notice` key**
   - The three CLI verbs print it: covered. `boardcli/doc.go`: covered.
   - The `--record-file` branch drops it, but a run agent is refused there: fine.
   - `hubview/boardwrite.go:211` is the operator's write: not affected.
   - **Help text that defines `notice`: not covered, finding 2.**
4. **`writeReporting` signature (variadic)**: all callers compile and are right.
5. **`loom-fragment-run-limits`**
   - All includers get the text through the template.
   - `jobtexts_test.go` phrase row: its phrases are unchanged.
   - `loom-run-calls-spec.md:90` ("in the task's project") still holds, and also serves the parent, whose notes get no default. Covered.
   - `darn-fragment-report.md:14`: names no project, so the default applies. Consistent.
6. **Sampler stencil**: points at the fragment and drops no rule. Covered.
7. **`docs/overview.md`**: updated. Lines 544, 1910 and 2059 still hold.
8. **PATTERN entries**: the directive declares no changes. No `Pattern-Departure:` trailer, and none needed except for finding 1.
9. **Commit messages**: they match the diff.

**Findings**

1. **BLOCKING, class `design`**, location `docs/research/goal-driven-research.md:7` (also `docs/research/README.md:57`)
   - Summary: the diff builds this study's recommendation, but the preamble and index entry still read "open; nothing has yet acted on the study", which breaks `PATTERN-research-preamble`.
   - Evidence: gap 9 of the study recommends "set the project in code when a run's agent files a note without one, beside `stampFiledBy`", and its "Bugs found on the way" names the same sampler and `stampFiledBy` defects. `pattern/PATTERN-research-preamble.md` requires a change that acts on a study to update both in the same change. Both lines stand at the review base and the diff touches neither. The test cannot catch this; the background file calls it review discipline.
   - Fix: set `status: acted-on`, give an outcome naming what landed with its slug `run-note-default-project`, and update the index outcome to match, not opening with a status word. Leave the rest of the report as it is.

2. **LOW, class `consistency`**, location `internal/boardcli/cli.go:718` (also `:625` and `:1063`)
   - Summary: the help of `upsert-batch`, `merge` and `upsert` says what the `notice` names and lists only siblings. It now also names the project the board chose.
   - Evidence: `cli.go:625`, `:718`, `:1063`; the 2000-byte cap is at `cmd/lym/clitree_test.go:173`. The change description says `upsert` is at the cap. That reason does not cover `upsert-batch`, whose text is far shorter. I did not measure `merge`.
   - Fix: add the chosen project to the notice sentence in `upsert-batch`, and in `merge` and `upsert` where the cap allows or by shortening that sentence.

3. **LOW, class `consistency`**, location `internal/boardengine/config.go:71`
   - Summary: the `HubShortname` doc names `filed_by` as the only thing that depends on the shortname. It now also decides whether the note gets the run's project, so a caller that leaves it empty turns that off with no hint.
   - Evidence: `config.go:70-72`; `noteproject.go:15`.
   - Fix: say that the note carries `filed_by` and takes the run's project only when `StrandName` carries this shortname.

**Outside my lens, for the handler:** `boardNoteFiler` uses only `task.Project`, so a follow-up filed for a run on a beam's own entry would land in the root. The code predates the diff, and I did not check whether such a run can reach an arbiter.

**Tool calls (4)**
- `triageguard.go` and `config.go`: my context lacked the triage guard's verdict on a new note and the `HubShortname` doc.
- Search for strand naming in the intake, triage, dobby and hubgeom packages: my context lacked how those strands are named. It did not show the intake strand's slug, so that point rests on the overview text.
- Search of docs, stencils and help for text on notes without a project and on `notice`, plus the `merge` help and the help cap: not in the manifest.
- Study state at the review base and the index's preamble rules: my context had the current text but not the base state or the field definitions.

No throwaway repository was created.
