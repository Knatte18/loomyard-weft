```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward that the fix added to the decision record (fix-way-forward lens).

- **LOW**, D3's rewritten slug rule ("any other slug is refused before anything runs, naming `board list` as the way forward"): the refusal points a tented caller to a command that lists the wrong board and cannot settle the question.
  - From inside a tent, plain `board list` runs on the caller's own hub. The sandbox's board needs `lym sandbox &lt;shortname&gt; board list`.
  - The new rule also admits only slugs of task worktrees that the sandbox's fabric lists on this machine. A board entry that is filed but not started has a slug and no worktree, so `board list` cannot tell the caller which slugs will be admitted.
  - Evidence: D1 ("Inside a tent it sends the request to its own hub's creel daemon…"), D3's new slug sentence, and `fabricengine.List` (`internal/fabricengine/worktreelist.go:25`), which lists git worktrees rather than board entries.
  - The refusal could name `lym sandbox &lt;shortname&gt; board list` and say that only a started task's slug is admitted.
- **LOW**, the tier 2 smoke row "its `drift defer` of a sandbox task passes `drift defer`'s caller check": the expected result can only be seen from the refusal text.
  - `drift defer` runs only in a worktree whose run has Drift rows (`internal/driftcli/doc.go:5-7`), and any later step can refuse it.
  - The row does not say whether the sandbox task needs a run with Drift rows, or what result the test asserts: success, or a refusal that is not the caller check's "is not the run's parent" text (`internal/driftcli/amend.go:151`).
  - Unless the criterion names that state and that assertion, the test cannot be written to show the permit works.

Tool calls: none; my context held everything this lens needed. No throwaway repository was created.
