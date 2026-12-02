```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied, for F1 to F6.

**LOW: the board skill's `--project root` line contradicts the F3 behaviour.**
- Changed text: `plugins/ly/skills/board/SKILL.md`, the added line "`--project root` keeps the entries under no project".
- The F3 fix made `root` also keep an entry whose project names no project on the board, such as a done member of a removed project.
- The fixer updated the doc comment, the `cli.go` help text, `internal/boardengine/doc.go`, `internal/boardcli/doc.go` and `summary.md` for that. The SKILL line, written under F5, still gives the narrower meaning.
- The case: an agent that reads only the skill sees a done member of a removed project missing from `--project root`. It then reads the skill as saying the entry is listed nowhere.
- The skill is the surface the review says agents learn the verbs from.
- Fix: end the sentence with "or whose project names no project on the board".

The other proposals held up against the cases I built:
- **F1:** The skip condition `project.Kind != KindProject || (stays && kept.Kind == KindProject)` treats a rename as staying, because `loaded` is keyed by the new slug. A kind change from project to note with only done members passes, which matches the removal rule. The refusal's new tail "then remove the project or change its kind" reads correctly for both writes.
- **F2:** `!os.IsNotExist(statErr)` sends any other stat error to `loadStore`, which returns it. A missing board directory still gives the empty store.
- **F3:** Under root, `!projectSlugs[brief.Project]` includes an empty project. A named project keeps its exact match. A task naming a non-project entry cannot exist, because `checkProjectField` refuses it.
- **F4:** The doc and `summary.md` wording agree with the older merge check in `checkRemovedProjectsUnnamed`, which counts done members too.
- **F6:** The CLI-layer test lost its refusal check. That refusal is still pinned at tier 0 by `Refused_ghost` and `Refused_a`, and the CLI error-to-exit-1 path is exercised by other steps. This is not a finding under the rubric.

Tool calls made: none. My context already held every changed file.
Throwaway repositories created: none.
