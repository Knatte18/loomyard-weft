```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F1–F8 fixes.

no findings

- **F1:** A write giving a dossier `kind: task` and `labels: [bug]` is now refused, because `prior` is a dossier. A new entry (`prior` nil) and note writes behave as before. `validateLabels` passes `prior` to the one changed signature, and the new table row failed before the fix.
- **F2:** A dossier with no status file now gets the start refusal before the hub board is opened. A board read error is still a probe error, and other entries take the same path as before. The new row failed before the fix.
- **F3:** With `cfg.Dossier` on, the writer's prompt drops the bug passage and `EntryLabels` returns no labels. This relies on the review's statement that the red-first gate is the only reader of that field; my `EntryLabels` grep showed no other. With it off, nothing changes. No test was added for this branch.
- **F4–F8:** These change only stencil text, comments and one halt message. The `way forward:` marker and the report path are still in that message.

Tool calls made: none.
