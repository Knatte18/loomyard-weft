```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings.

**Finding sets left unchecked:** none of F1–F3 or F5–F9 (F4 is the parent's decision and not part of the fix).

**Findings**

1. **LOW.** Changed text: `internal/heddleengine/glossary.md:17` (F8). Two other descriptions of the same triage agent were left as they were, with no word of the release:
   - `contracts/stencils/stencils.go:760`: "The session bundles the line's notes into draft darn or motif tasks, or skips a note, and hands the rest to the orch."
   - `internal/agentname/agentname.go:61`: "a triage strand, which bundles a dobby's listed notes into draft tasks."

   The first is the close twin of the glossary sentence that was fixed.

2. **LOW.** Changed text: `internal/dobbyengine/triageagent.go`, `triageHandOnLine` (F5). When no made task is a draft, the clause now carries only listed notes' waits. The doc comment on `releaseClause` (`internal/dobbyengine/triage.go:622`) still says "asks the orch to release the tasks a triage agent made, which items names with their waits", though `items` may now hold no task at all. The posted line then opens "settle the tasks made, releasing each task …: the note `beta`, …", which asks for no release of a made task.

3. **LOW.** Changed text: `README.md:80` (F2), "releases each one itself, bar a `feature` task". The agent also leaves a draft when a task's body records an operator hold, or when it stays in a project other than a done project, a beam or the bundled-fixes project (`triageAgentReleaseWrite`, `internal/dobbyengine/triageagent.go:87-90`). It releases nothing at all where the `release-draft` row withholds the release (`triageReleases`). The project exception depends on the pending F4 ruling.

The rest agrees: `docs/overview.md`, `dobbyengine/doc.go`, `role-triage.md` and the triage agent stencil match the F1, F5, F6 and F9 changes.

**Tool calls**
- Grep for release-write descriptions: the parent's context showed only some of these sites (F9, F7).
- Grep for draft and wait wording: needed to find twins of F1 and F2 outside the files the parent read.
- Grep for hand-on, settle and tenter references: needed for the F5, F6 and F3 sets.
- Read of the tenter step doc comments, `stencils.go:757-762` and the log for those files: the parent's context held none of them.

I created no throwaway repositories.
