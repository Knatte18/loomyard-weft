```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff 00a3da6d..HEAD to the goal points of the board entry.

**Decisions.** The record has a `## Goal` only, no `Added after Discussion` entries and no Rulings.
- G1: a bundle's create write sets a `title` that covers every note in the group, in the prompt.
- G2: the same title write is allowed in whatever the board lets the triage agent's strand write, which is the guard.
- G3: a group of one note keeps its title.

**Changes, each with the decision it traces to:**
- C1, `internal/boardengine/triageguard.go:227`, the `case field == "title" && len(removed) > 0:` branch in `judgeTriageCreate`: builds G2. It also keeps G3 enforced on the board, because a create write with no folded notes still falls to the default refusal.
- C2, `triageguard.go:73-74`, the new wording of the `triageWrites` way forward: forced by C1, since the refusal's way forward must name the write C1 now allows.
- C3, `triageguard.go:195`, the added line in the `judgeTriageCreate` doc comment: forced by C1, since the comment's list of changeable fields would be stale.
- C4, `internal/boardengine/doc.go:435`, the added line in the triage strand section: forced by C1, since the package doc's statement of what a create write may change would be stale.
- C5, `internal/dobbyengine/triageagent.go:75-78`, the create-write text in `triageAgentWrites`: builds G1 (the bundle's `upsert` sets a `title` covering every note) and G3 (a group of one note keeps its title).
- C6, `internal/dobbyengine/doc.go:934-936`, the triage agent bullet: forced by C5, since the doc restates what the prompt asks of each group.
- C7, `internal/dobbyengine/doc.go:919`, two lines of the owed-flag bullet joined into one (commit 44a651d6e): forced by C6. C6 added a line, and the file sits at the 1000-line cap of `PATTERN-file-length`, as `wc -l` confirms. The join changes no wording. Whether the join meets the repo's comment and commit conventions belongs to the affected-set lens and the handler, not this lens.
- C8, `internal/boardengine/triageguard_test.go:129-135` and `:162`, the rows `MergeTitlingTheBundle` and `TitleOfAGroupOfOne`: forced by C1. They test both sides of the new branch, G2's pass and G3's refusal.

**Decisions, each with the changes that build it:**
- G1: C5, with C6 following it.
- G2: C1, with C2, C3, C4 and C8 following it.
- G3: C5 in the prompt, and C1's unchanged default refusal on the board, which C8's `TitleOfAGroupOfOne` row pins.

**Findings:** none. Every change traces to a goal point or is an edit a traced change forces, and every goal point has a change that builds it.

Tool calls: none. Throwaway repositories created: none.
