```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 `fix` proposal the fixer carried out, through the fix-proposal lens.

**1. MEDIUM: the release ask can name a task that is already released, running or done.**

Changed text: the release clause in `settleTriageAgent` and `triageHandOnLine` (`internal/dobbyengine/triageagent.go`), and the bullet "release each task you make once it is made, and each the line names as the agent's" in `role-triage.md`, with its twin in `autonomy-kind-triage.md`.

The proposal assumes the agent's tasks are still drafts when the line arrives. Nothing guarantees that:
- `offerDrafts` (`internal/autonomyengine/release.go`) offers any draft where `release-draft` reads orch. It does not leave out the drafts of a running triage agent.
- Its quiet window is 10 minutes, and the agent's default timeout is 20.
- So the agent can make `alpha` early and then run on to its deadline or a late escalate. The orch gets the draft offer, releases `alpha`, and its run starts.
- The settle line or hand-on then asks the orch to release `alpha` again.
- The hand-on's `made` list comes from `triageAgentBoardWrites`, which counts every listed note that is now `KindTask`, whatever its status and whoever promoted it. That includes a note the operator promoted during the run and means to keep as a draft.
- The asked step is `lym board set-status '{"slug":…,"status":null}'`. `Store.SetStatus` writes the nil status and calls `clearEndedRunFacts`. I saw no refusal for clearing a run status (I grepped `IsRunStatus` in the validate and CLI files and found nothing), so this could wipe a running or done status.

Neither stencil says to release only a task that is still a draft. The smallest change is to say that in both stencils. Another is to leave tasks that already have a status out of the items in Go.

I found nothing else in the proposal that breaks. A failed post of the releasing line leaves the tasks as drafts, which the draft offer still covers.

Tool calls:
- Grep for draft offer and triage record code: my context had no `autonomyengine` source.
- Read `offerDrafts` in `release.go`: to see whether drafts of a running agent are held back.
- Grep for set-status rules: to locate the write the ask runs.
- Read `SetStatus` in `store.go` and `board.go`, and `projectrelease.go`: to see whether releasing a non-draft is refused.
- Grep `IsRunStatus` in the validate and CLI files: to check for a guard elsewhere.

I created no throwaway repositories.
