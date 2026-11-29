```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F2, F4; F3 was fixed differently, so it is outside this lens).

no findings

- **F1:** the row's expected line follows from its input, and the fixer saw it fail with the `runfsm.Paused` arm removed and pass once the arm was restored.
- **F2:** deleting the row loses no coverage, since it set batten `blocked` and so never depended on the `runfsm.Halted` arm. The replaced summary bullet matches the new row.
- **F4:** `orch` is one word, passes `lym loom validate-description`, and names what a wrong contract rule would affect.

Outside my lens: the Design decisions section of `_lym/landing/summary.md` mentions only the `[run watch]` passage of `orch-role.md`, not the "After landing" passage that F3 now also changes.

Tool calls: none.
