```yaml
lens: code-affected-set
outcome: reported
```

Lens task: trace what the diff's changes force outside the lines it touches, and flag any member of that set the diff leaves wrong.

**Affected set, change by change**
- **`Task.Parked` field and `parkedKey`.**
  - `replayFields` now carries the field. Its readers are `intakeguard.go:186` and `replay.go:663/725/739/780`, and they pick it up through the table. Covered.
  - `scopeChanged` doc in runlock.go was updated. Covered.
  - Older binaries keep the key through `Unknown`, per PATTERN-tolerant-records. Covered.
- **`UpsertPayloadKeys` gains `parked`.**
  - `boardcli/payload.go:109` reads the list, and `store.go:645` reads it for the allowed set. Both are covered automatically.
  - The upsert help text in cli.go and boardcli/doc.go are updated. Covered.
  - `plugins/ly/skills/board/SKILL.md` does not mention `parked`. Not covered, see F2.
- **`BriefTask.Parked` / `ParkedBy` and the `--text` row suffix.**
  - The readers are `lym board list` JSON consumers. The fields are omitempty, so unparked output is unchanged.
  - `plugins/ly/skills/board/SKILL.md:26-31` and `:172-177` document the list's fields (`parent_beam`, `queue`, `q<n>`) and not the park. Not covered, see F2.
- **Release refusal in the write section.**
  - Callers: `fronttask/hub.go:47`'s `Release` uses SetStatus on a front task, which is exempt. Covered.
  - `role-autonomy.md:146,179-181,225-226` (orch full-autonomy release) is not covered, see F1.
  - `orch-role.md:40` (release on approval): the refusal names its own way forward. Covered.
- **Agent-session park-change refusal, which also covers removal of a parked entry that is not done.**
  - Callers that remove entries: `fronttask/hub.go:48` (`RemoveEntry`), `battencli/land.go:153` (`Prune(true)`, done entries only) and `boardcli/cli.go:373`.
  - Prune is covered.
  - `fronttask`'s removal of an operator-parked front task under an orch strand would be refused. That is an edge case and I found no evidence it happens in practice. No finding.
- **dobby `TaskView.Parked` and `heldByEntry`.**
  - `dobbyengine/doc.go` was updated. Covered.
  - `docs/overview.md:541` describes the Queue cell's holds. That is the README render, which the diff leaves unchanged on purpose, so it stays consistent. Covered.
- **Triage `NoteView.Parked`.** `dobbyengine/doc.go:563` was updated. `docs/overview.md:927` describes the triage line generically. Covered.
- **`stampReleases` refactor into `releases`, and the move of the merge helpers to merge.go.** Only internal callers. Covered.
- **Declared PATTERN changes.** The directive declares none, so nothing to land.
- **Commit messages.** There are no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none is needed.

**Findings**

F1. BLOCKING, class `scope`, location `contracts/orchrole/role-autonomy.md:146`.
- **Summary:** the goal's "full auto's release of buildable notes skips them" is the orch's full-autonomy release pass. Its contract still tells the orch to make and release a task from every buildable note and to "release every draft task". It also says to release a task in another project "only through that project".
- **Effect:** the orch walks into the park refusals. Because "One failing member refuses the whole write" (`projectrelease.go`, `setStatusReleasingProject`), one parked member also blocks the project release of all its unparked siblings.
- **What the diff does:** it only filters the dobby triage line. It never tells the full-autonomy pass to skip a parked note or draft task, or one under a parked project. It also does not make the project release skip parked members.
- **Evidence:** `role-autonomy.md:146-147`, `:179-181`, `:225-226`; `projectrelease.go` `setStatusReleasingProject` loop; `park.go` `checkParkedReleases`.

F2. LOW, class `consistency`, location `plugins/ly/skills/board/SKILL.md:31`.
- **Summary:** the board skill lists what `lym board list` / `get` carry and what a `--text` row shows. It gains neither `parked` / `parked_by` nor the `parked: <reason>` / `parked by <project>` row suffix.
- **Evidence:** `SKILL.md:28-31`, `:175`.

**Tool calls**
1. A grep of stencils, specs and docs for park wording, of `.md` docs for the list and upsert field names, of `UpsertPayloadKeys`/`replayFields` consumers, and of remove/prune callers outside boardengine. My context held none of these consumers.
2. A grep of the board skill, the orch contracts and `fronttask/hub.go` for release and listing text. The first grep pointed at these files and my context lacked them.
3. A read of `role-autonomy.md:144-150` and `:179-192` and `SKILL.md:26-32` and `:172-177`, to cite the exact full-autonomy release and listing text.

I created no throwaway repositories.
