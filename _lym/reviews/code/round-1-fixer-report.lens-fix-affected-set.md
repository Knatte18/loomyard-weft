```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F7 fix change set.

Unchecked findings: none of the set-premised ones (F7, F1, F3, F6). F4 is a single added test row, and F5 is one branch.

1. **LOW**: F7 left blanket "each run notice goes to a piecer" sentences unqualified.
   - `internal/dobbyengine/piecer.go:2` reads "It takes each run notice, and each chase of an operational stop."
   - `internal/dobbyengine/template.yaml:22`, the `piecer:` key comment, reads "the cold agent this worktree's dobby starts under beam.autonomy full for each run notice and each chase of an operational stop".
   - Both are twins of the sentences the fix qualified at `docs/overview.md:2274` and `internal/dobbyengine/doc.go:254`. Both need "bar a quiet one whose idle stall the dobby's nudge takes". Check any test or seeded copy that pins the template text before editing it.

2. **LOW**: F1 left a twin of the batching condition stale.
   - `internal/autonomyengine/mailbox.go:119` reads "a held-turn notice of an agent within its wait is batched instead".
   - Batching now also requires the autonomy-route row to give lym the item at the run's level (`wait.go` `batchHeldNotice`), so a notice within the wait is mailed at `off`.

The F3 sites (`offer`'s one caller, `autonomyengine/doc.go`, `docs/overview.md`) and the F6 wording sites showed nothing stale in these searches.

Throwaway repositories: none.

Tool calls:
- grep for run-notice, piecer and quiet-notice sentences across the repository: my context held only the two sites the review named and a narrow grep of two files.
- grep for held-turn, draft-offer, drop-rule, `offer(` and `endWait(` sites: my context lacked the rest of the repository, including `mailbox.go`.
