```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checked that each way forward the fix added (D2 wake-restart rows, D4 sheddriver flow rows, D4 red-first diff cases, D7 figures file and `--no-carry`, Notes) can be carried out from the state it names.

**MEDIUM: D7's "and commits it" is a step a card cannot carry out**
- **Changed text:** D7, "into the run's tracked file `_lym/landing/test-cut-figures.md` (new) and commits it".
- **Issue:** `_lym` in the worktree is a symlink to a separate repository, so a card's commit in the project repository cannot stage the file. The run's `_lym` records are committed by the loop that owns them, not by a card's agent.
- **Evidence:**
  - `ls -la _lym` shows `_lym -> /home/knatte/Code/loomyard-LYMHUB/test-cut-shed-weft/_lym`.
  - `git -C <worktree> check-ignore -v _lym/landing/x.md` answers "fatal: pathspec '_lym/landing/x.md' is beyond a symbolic link". A `git add` of the same path hits the same refusal.
  - `instruction-fix.md` says "The records under a `_lym` path are owned by the loop that spawned you" and "nothing here ever authorizes an `_lym` commit".
- **Way forward:** drop "and commits it", or say that the run's own record commit carries the file. Writing the file is enough for the rows to outlast the `package_costs` overwrite. The Notes bullet already says only "writes", so it needs no change.

The other ways forward hold:
- **D2 wake rows:** each case maps onto inputs of the staged function, the no-stamp case included (`drive_test.go:408`).
- **D4 sheddriver rows:** the pause, wait-record, hand-over and failed-spawn rows are reachable through the existing rig, since `TestGoDriver_Settle` drives them today. Leaving out `Wait` means the wait row uses a `Wait` stub, which avoids the real clock.
- **D4 red-first diff cases:** they pass a merge base, so they reach `ChangedPaths`.
- **`--no-carry`:** it exists in `lym gate test --help`.
- **Describe:** the Describe writer reads the decision record, which now names the figures file, so it can find the rows.

No throwaway repositories were created.

Tool calls:
1. Bash: `git check-ignore`, `ls -la _lym` and a grep of two stencils for `_lym/landing`. My context did not show whether `_lym/landing` can be committed from the project repository.
