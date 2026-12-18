```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fixer carried out (F1 to F7).

**LOW: `internal/arbiterstop/readers_integration_test.go`, `TestNewReaders_ReadTheTaskWorktree` (F7, proposal carried out as written)**

The restored test keeps a name that claims the readers read the task worktree, but nothing in it checks that any more. The level assertion was the only one that did.

- The one remaining assertion, `EscalationFacts("Plan-Write")`, returns at `arbiterstop.go`'s `!isBouncer` branch before any path built from `location` is used.
- A `NewReaders` pointed at the wrong reviews directory would still pass.
- The proposal also had the test build a real hub with `hubforge` (194 git processes in the run) for a branch that reads nothing from disk.

No findings on the other proposals:

- **F1:** `autonomy-kind-run-post.md` and `autonomy-kind-question.md` agree with the new hold rule, and the chase and beam holds do not contradict it. Orch holds now reach the operator only through the pane or a knock-off, which follows the decision to report holds in the pane.
- **F2:** the restored wording still gives the orch the alternative of naming a package or single-test run, so it is never stuck waiting on the operator.
- **F3:** the description validates.
- **F4:** the three lines do not contradict `orch-role.md`'s `[dobby notice]` text.
- **F5:** `stopclass.Settle` takes no level, and `Decide` is still per action and reading, so the new glossary line holds.
- **F6:** a dropped entry can only be an old review or budget escalation hold, because operator-stamped halts were never marked `escalated` by the base code. Successful holds (`HoldOwed` false) are left in place.

Tool calls:

1. Grepped the `contracts/orchrole` and autonomy stencil files for holds, and listed `internal/stopclass` with the gate-hold kind. My context held only `orch-role.md`, `role-run-calls.md` and the gate-hold stencil.
2. Grepped the doc comments of `Settle` and `Decide`. My context had not read `stopclass`.

No throwaway repository created.
