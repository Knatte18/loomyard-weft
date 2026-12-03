```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each step of the new procedure in `role-autonomy.md` ("Releasing every other note" and the opening that introduces it) and of the `board-policy.md` and glossary changes with a concrete board state, and checked each against the board and dobby code.

**Per-branch list**

1. **Trigger: "on each `[dobby triage]` line".** Case: a beam's orch at `full`. Not correct. Only the prime's dobby posts triage lines (`internal/dobbyengine/doc.go:551`), and only when a bug note is unseen or due (`internal/dobbyengine/triage.go:198-199`).
2. **Trigger: "on each line saying a run landed".** Case: the default config. Not correct. `land_notice` defaults to `"off"` (`internal/dobbyengine/template.yaml:7`), and the notice goes only when it reads on (`internal/dobbyengine/landnotice.go:3`). Only a landed motif run's line goes regardless.
3. **Trigger: "on the first turn you take under `full`".** Case: the operator clicks the toggle from on to full mid-session. Not correct. `autonomy-step` writes config and posts nothing to the orch (`internal/beamcli/autonomytoggle.go:95-98`: "the orch reads it at its next decision"). Nothing tells the orch this turn is its first under `full`, and no turn may come at all.
4. **"Take only entries whose `parent_beam` is your own worktree".** Case: a note with `parent_beam` `root`, read by the prime's orch. Correct: `list` and `get` carry the field (`internal/boardcli/cli.go:1089`).
5. **"Skip a Sketch… and a note that carries `outsider_text`".** Case: a note with `outsider_text` true. Correct: the field is in the entry's JSON (`internal/boardengine/task.go:91`).
6. **Re-read after the merges, leave the bundle a note if it carries `outsider_text`.** Case: a merge folds in an outsider-text note. Correct: a merge sets `outsider_text` (`internal/boardengine/store.go:632`).
7. **"A note that waits on another board entry is built all the same".** Case: note A depends on note B, and B is left because it waits on a credential. Not correct. A's task is released and waits on B indefinitely, so it is effectively held back by something outside lym, which the rule says should stay a note.
8. **Grouping and chaining: `depends_on` names "each running or released task carrying one of its module labels".** Case: one pass with notes N1 (`boardengine`, `boardcli`) and N2 (`boardcli`), grouped into two packages. Not correct. Both groups are promoted before "Then release each task", so when each task's `depends_on` is computed the other is still draft. Neither names the other, and both release to run in parallel on `boardcli`.
9. **"It stays in the project of the kept note… Then release each task".** Case: the kept note sits in draft project P. Not correct. A null `set-status` on a member goes through plain `SetStatus` (`internal/boardengine/projectrelease.go:37-38`, `internal/boardengine/store.go:824-836`), which has no project gate. The task is released alone, while the draft-task bullet says a draft task in a project waits for the project's release, which is the operator's call.
10. **Draft task release: "Release a draft task that belongs to no project as it stands".** Case: a draft task with `recipe: motif`. Not correct. The orch releases it and starts a motif run, while the opening says making a motif task stays the operator's call. The section excludes Sketches but not draft tasks of the motif or raddle recipes.
11. **Profile pick.** Case: a single enhancement note touching one package. Correct, `light`. `promote` takes no profile, but `upsert` sets one (`internal/boardcli/cli.go:711,738`), so the step can be carried out.
12. **Severe class 2 wording change.** Case: a run needs a new task. Correct.
13. **`board-policy.md` and glossary.** Case: read against the new section. Consistent with the new rule.

**Findings**

- **MEDIUM, design.** `contracts/orchrole/role-autonomy.md:184-185`. Under default settings none of the three triggers for reading the board reliably fires:
  - a beam's orch never gets a triage line;
  - landing lines are off by default;
  - switching to `full` mid-session tells the orch nothing.
  
  So notes filed later wait for the operator again, which is the gap the board entry asked to close. Evidence: `internal/dobbyengine/doc.go:551`, `internal/dobbyengine/triage.go:198-199`, `internal/dobbyengine/template.yaml:7`, `internal/dobbyengine/landnotice.go:3`, `internal/beamcli/autonomytoggle.go:95-98`.
- **MEDIUM, design.** `contracts/orchrole/role-autonomy.md:196-209`. Tasks made in one pass don't chain to each other. Every group is promoted before any task is released, and `depends_on` names only running or released tasks, so two new tasks that share a module label are released to run in parallel on one package. Evidence: `contracts/orchrole/role-autonomy.md:203-204,209`.
- **MEDIUM, design.** `contracts/orchrole/role-autonomy.md:205-209`. A kept note in a draft project is promoted, kept in the project and released on its own, because a member's `set-status` bypasses the project. This contradicts the bullet that holds draft tasks in a project for the project's release. Evidence: `internal/boardengine/projectrelease.go:37-38`, `internal/boardengine/store.go:824-836`, `contracts/orchrole/role-autonomy.md:208`.
- **LOW, design.** `contracts/orchrole/role-autonomy.md:206`. "Release a draft task… as it stands" has no exclusion for a draft task whose recipe is `motif` or `raddle`. That lets the orch start motif work the opening reserves for the operator. Evidence: `contracts/orchrole/role-autonomy.md:150`.
- **LOW, design.** `contracts/orchrole/role-autonomy.md:191`. A note that depends on a note left waiting on something outside lym is still built and released. Its task then waits on that note indefinitely, contradicting "leaving only a note that waits on something outside lym" (`contracts/orchrole/role-autonomy.md:147`).

I created no throwaway repositories.

Tool calls:
1. `internal/boardengine/store.go` 824–880 and a grep of `board.go`: whether `SetStatus` on a project member checks its project. The manifest held only `projectrelease.go`.
2. A grep of `internal/boardengine` for draft-project validation: whether any validation refuses a member's release in a draft project.
