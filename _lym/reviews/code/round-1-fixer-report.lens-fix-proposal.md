```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed (F1–F3, F6–F9). Two findings.

1. **MEDIUM. `README.md:80`, "at `full` a triage agent makes tasks from them and releases each one itself, bar a `feature` task."**
   The code does not hold this bound. The release write's prompt (`triageAgentReleaseWrite`, `internal/dobbyengine/triageagent.go:87-90`) also keeps a task a draft when its body records an operator hold, or when it stays in a project other than a done project, a beam or the bundled-fixes project. The agent gets no release write at all when `triageReleases` is false, for example when a `beam.autonomy_cells` override takes `release-draft` from the orch (`internal/dobbyengine/triage.go:425-434`).
   A reader whose task sits in a live project would expect it to be released. The project exception is F4, which is still with the parent, so wording such as "releases them where the autonomy table and its rules allow; a `feature` task stays yours" holds under either ruling.

2. **LOW. The restored "The tenter policy watch" section in `internal/dobbyengine/doc.go`, and the deletion of `doc_tenter.go`.**
   F3's proposal assumed the deleted detail lives on in the step functions' doc comments. One fact does not: "Without it the next launch or restart stops, unless this machine already approved that content."
   The `watchTenterPolicy` comment only mentions a change made before the first read showing "at the next launch's or restart's refusal", and the `ChangeLine` field comment only says the line names the approval. Adding that sentence to the restored bullet keeps the consequence of not approving; `doc.go` has room under the 1000-line cap.

No breakage found in the other proposals:
- **F9:** the board's sibling warning ("chain one after the other", `internal/boardcli/cli.go:1476`) can still be followed, because the agent can make its still-draft task wait on an already released sibling.
- **F3, budget alerts:** the other dropped detail is in the `alertTenterBudgets` comment.

No throwaway repositories created.

Tool calls:
- `grep` of `boardengine` for the sibling notice: the board's notice text was not in my context.
- `grep` of `tenterbudget.go` and `tenterpolicy.go` for doc comments: neither file had been read.
- `grep` of `boardcli/cli.go` and `sed` of `boardengine/doc.go`: the warning's "chain" wording was not in my context.
