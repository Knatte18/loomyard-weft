```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F13 proposal, which the fixer carried out as proposed. I looked for concrete cases where the proposed change is wrong.

Proposals checked: F13 (D2 line 41, D4's `BudgetFindings` field, the D4 Bound mixed-rule mechanism, the entry drop at Webster and Weaver, and the D4 acceptance row).

**MEDIUM: the landing verify's rerun can be the whole command, and that site is given no entry drop.**
- Changed text: D4 Bound. It describes `rerunTestFailure` as a rerun "which runs the failed tests alone and so never runs the budget check". It limits the verified-entry drop to "Webster's and Weaver's reruns".
- Case: a mixed result whose report names no Go tests, or whose `FailedTestsCall` render fails. `rerunTestFailure` then reruns the whole gate command. A pass of that rerun writes the command's verified-tree entry for HEAD's tree. The site returns the budget-only result and halts. On `lym loom resume`, the landing `check` finds that entry and skips, so the over-budget package lands at Finalize.
- Evidence:
  - `internal/landingshed/verifygate.go:398-406`: `rerun := command`, which is replaced only when `FailedTests` names tests and `FailedTestsCall` succeeds.
  - `verifygate.go:327-331`: `runMarked` calls `g.verify` on the same paths.
  - `verifygate.go:335-336`: "verifytree skips the run when its record already names the tree and the command".
  - `internal/verifytree/verify.go:387-388` and `499`.
- What would close it: the record should say the landing verify also drops the command's entry before it halts on a carried budget finding, whenever its rerun was the whole command. It should also drop the claim that this rerun never runs the budget check.

The other parts of the proposal hold:
- Carrying the first result's finding over a whole-rerun pass at Webster and Weaver matches D4's rationale, which says a whole-verify rerun would re-judge D3's measurement outside D3.
- The D2 line 41 wording now agrees with D3 lines 66-68.

Tool calls:
- One grep of `runMarked` and `check`'s doc in `internal/landingshed/verifygate.go`. My context showed only lines 370-429 of that file, so I needed it to confirm the landing rerun goes through the skipping `verifytree` path.

No throwaway repositories created.
