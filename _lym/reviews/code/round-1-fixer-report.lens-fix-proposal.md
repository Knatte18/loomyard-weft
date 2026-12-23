```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fix carried out (F1 to F7).

no findings

I tried to break these proposals:
- **F1:** the clause is accurate. In the `fabriccli` inventory, the test files the cut deleted or rewrote match only the two rows it names. `anchorFake` and `TestRemover` still stand.
- **F3:** gating the view action on `polls >= passPolls` leaves the refusal rows alone, since both counts are 0 there. An `||` in place of the `&&` in the loop's exit condition would give no wait, so the test still catches it.
- **F4 and F5:** the new rows build states the code can reach. A pass error swallowed inside `passesInFlight` would still reach `apply` and fail its row. The restored error fields add nothing relative to the merge base.
- **F6:** `cloneflow_test.go` does hold the `--single-repo` and `--discard-work` rules, and the `fabriccli` tests hold no other assertion on the dropped usage or worktree-context refusals.
- **F2 and F7:** nothing to report.

I created no throwaway repositories.

Extra tool calls:
- `grep` over `docs/research/no-fake-other-modules/` for the deleted test files and `fabriccli`, because the inventory was not in my context.
- `grep -A14` of the `## fabriccli` table in `fabric-batten.md`, because the first search showed only the rows that named a matching file.
