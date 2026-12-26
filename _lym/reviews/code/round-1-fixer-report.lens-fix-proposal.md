```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were applied as written. There are two LOW findings and nothing BLOCKING or MEDIUM.

1. **LOW:** F1's `checkDossierLabel` change, its docstring in `internal/boardengine/dossier.go`, and the added line in `labels.go`.
   - **Problem:** "A dossier stays a note whatever labels the write gives it" holds for one write only, and two writes still make the dossier a task.
   - **Case:** first upsert the dossier with `labels:["bug"]` and the kind unchanged. `checkDossierLabel` returns nil for any note. Then upsert it with `kind:"task"`. The prior entry now fails `IsDossier`, so the write passes and the task keeps the whole report as its body.
   - **Evidence:** the `t.Kind == KindNote` early return, plus `IsDossier` keying on the dossier label. From reading only, I saw nothing that refuses a change of a note's type label, and I ran no test.

2. **LOW:** F5's `land_notice` comment in `internal/dobbyengine/template.yaml`, "bar a motif run's and that of a run that ended as a dossier".
   - **Problem:** that clause carves exceptions out of "the line of a landing that changed a file of its parent branch". A dossier run never belongs to that set, because Dossier-File halts on any changed path and nothing lands. The exception suggests a dossier run can change the parent branch.
   - **Evidence:** `internal/loomshed/dossierfile.go` halts when `len(changed) > 0`, and `darn.dossier` in `internal/darnengine/template.yaml` says "nothing lands". The second addition in the same sentence, "goes whatever this reads", already says what is needed.

The other applied proposals held up:
- **F6:** `Store.Prune` removes a done note and strips it from `depends_on`, so the new sentence is true.
- **F3:** only `darn-recipe.yaml` has a `DarnWrite` row, so the override cannot switch off red-first on another recipe.

Calls made:
- A grep for the prune functions and the recipes with a `DarnWrite` row, because my context held neither.
- A read of `internal/boardengine/prune.go`, because F6's claim about prune was not in my context.

No throwaway repository was created.
