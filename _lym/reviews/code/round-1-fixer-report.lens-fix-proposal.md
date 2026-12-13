```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F2–F8).

**1. MEDIUM (F5 proposal, plus the fixer's extension of it): the drop rule can discard a body-declared ordering**
- Changed text: `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md`, "A wait on the task made from a note that became no task, or on a task you leave a draft, is dropped".
- Case: task B's body says task A must land first. A is left a draft, either for an operator hold or under the new ordinary-project rule.
- The sentence just before requires "each entry its body says must land first" in `depends_on`. This one drops any wait "on a task you leave a draft". B is then released and can run before A.
- A module-only wait is safe to drop, because A's later draft offer makes A wait on the released B. A body-declared order has no such backstop, since it would be reversed.
- The "or on a task you leave a draft" clause is not in the review's F5 proposal. Limiting it to the waits the notes' items name fixes this: a body entry stays in `depends_on`, whether or not its task is a draft.

**2. MEDIUM (F5 proposal): "one on a note folded into a bundle names the bundle's task" can order a `set-deps` cycle**
- Changed text: the same sentence in both files.
- Case: notes n1 (oldest), n2 and n3 are all labelled module `a`, and n2 is also labelled `b`. The orch groups n1 and n3 by package `a`, and n2 by package `b`.
- `releaseWaits` words "n2 waits on the task made from n1" and "n3 waits on the task made from n2".
- Under the new rule the bundle {n1, n3} waits on T2, and T2 waits on the bundle.
- The board refuses the second `set-deps` as a cycle, and neither file says what to do then. "less a task it bundles itself" does not cover it.
- A fix is to drop a wait whose target already waits on the task being set.

**3. LOW (F4 proposal): a later-released task can already wait on the new task**
- Changed text: "each still open task you released since the line was sent, from another line or a draft offer, that shares a module label with it".
- Case: the orch releases task R from a draft offer after the line went out, and R's `depends_on` names listed note N, which keeps its slug when promoted.
- F6 removes exactly such an R from `ModuleWaits`. This text tells the orch to add it back, and `set-deps` refuses the cycle.
- The same clause as in finding 2 covers it.

No case found against the other proposals carried out:
- **F2:** the project chain resolves without a worktree. A kept note's own `run_settings` can only make the gate stricter than the offer. A lone note stays in its own project by the role text.
- **F3:** apart from the interaction in finding 1.
- **F6, F7, F8:** nothing found.

Tool calls:
1. A grep for `bundled_fixes` across `contracts`, the board template and `triageagent.go`, to check whether a lone note's task can move to the bundled-fixes project. My context lacked the triage-agent stencil and the template line.
