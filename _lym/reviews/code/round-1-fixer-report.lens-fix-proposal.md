```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1, F2, F3, F4, F5).

No findings. I tried these cases and none broke:

- **F1:** the "on the host" half of the new outcome clause holds, since `internal/driftcli/amend.go:119-120` gates `drift defer` through `sandboxhub.MayDefer`. The broker half matches the orch admission in `sandboxCallerScope`.
- **F2:** "the hub's orch" reads as the listing hub's orch, which matches how the same template uses "the hub's".
- **F3:** the rewritten comments hold against `permits` and `sessionAdmitted`.
- **F4:** a task-worktree orch also fits "task strand placed outside the prime". The sentence that follows, in both the broker doc and the PATTERN entry, limits an orchestrator to the marked row.
- **F5:** an orch request with no sandbox field now reaches the `RuleRequest` refusal in `decideSandbox`. The changed condition still guards the nil dereference, and the handler already skips its host reads for a nil field. A non-orch prime strand still gets `RuleCaller`, as before, so the reviewer's "every other caller" wording is slightly too broad. No changed text repeats that claim.

Tool calls: one `grep` of `internal/driftcli/amend.go`, because my context did not show the host call site that the F1 clause relies on. I created no throwaway repository.
