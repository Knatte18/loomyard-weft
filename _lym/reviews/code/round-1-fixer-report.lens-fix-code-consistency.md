```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fixer's change set.

Findings whose set I left unchecked:
- F1: partly. I did not open `contracts/orchrole/role-triage.md`'s rendering of the `motif-from-note` row, and my grep of that file showed no matching line.
- F2: not the fixer's, so not checked.
- All other set-shaped findings were searched. F6, F10 and F12 turned up no missed member.

Findings:

1. **LOW** (F3 twin), `internal/boardengine/doc.go`, "# Recurring notes".
   The package doc's list of what a filed task takes omits `motif_reason`, while `recur.go`'s `recurringTaskFields` comment now names it.
   Evidence: "It takes the note's title, brief, body, labels, recipe, run_settings, profile, account, project and outsider mark".

2. **LOW** (F9 twin), `internal/boardengine/doc.go` (motif_reason paragraph) and `internal/boardengine/task.go:116`.
   Both still say a run's agent cannot "set or change" the reason, but the guard and the `motifreason.go` header now also refuse clearing it.
   Evidence: "A run's agent session cannot set or change the reason, and the replay merges it as a field." and "no run's agent sets or changes it."

3. **LOW** (F1 twin), `internal/stopclass/actions.go:363` (comment at `:63`) and the `motif-from-note` row at `docs/overview.md:2685`.
   The settlement row still reads "hand a note that needs a Discussion to the triage agent, to bundle into a motif task", with no limit by type.
   F1's new write text excludes a `bug` or `enhancement` note with no `motif_reason`, and it describes one note alone rather than a bundle.
   The table and the generated overview rows come from that string, so a change there has to keep them in step.

Tool calls (5 of 6):
- grep for recipe-motif offers across code and docs: my context showed only the three refusals the review named.
- grep for "sets or changes" wording and recurring-field lists: `doc.go` and `task.go` were not in my context.
- grep for other restatements of the profile and Discussion rules: the settlement rows and stencils were not all in my context.
- grep for `RecipeMotif` users and other read-only verb lists: not in my context.
- grep of the triage role, stencil and policy texts, plus `sed -n 376,392p internal/boardengine/doc.go`: none of these had been read.
