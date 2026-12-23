```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1 and F2, both fixed as proposed).

**1. MEDIUM: the new sentences leave out the beam's own landing.**
Changed text: `contracts/orchrole/role-beams.md`, "The new value reaches only tasks started after it, since a task's worktree forks the beam's `beam.yaml`.", and the `README.md` ending "changes it for the tasks started after that."

The set in the beam's worktree also changes how the beam itself lands, and it does so at once. The beam's place reads its own files (`internal/dobbyengine/tasksetting.go:341-346`), and `internal/beamcli/deps.go:461` resolves the beam's mode through `LookupPullRequest`. The same role file says further down that `beam.pull_request: review` makes `lym beam ready` open the beam's pull request.

Concrete case: an orch sets `review` on a running beam and reads "reaches only tasks started after it". It concludes that the beam's own landing keeps `off`, but the beam now waits for the operator's approval. A wording that holds: "Among the beam's tasks, the new value reaches only those started after it; the beam's own landing reads it at once." `README.md` needs the same qualifier.

**2. LOW: the command for a running task can succeed and change nothing.**
Changed text: `role-beams.md`, "For a task already running, run the same command in that task's worktree."

`lym config beam --set` writes the tracked worktree file by default. A `beam.pull_request` from the task's `run_settings`, or from its run profile's block, is in the task's local file, which Seed-Child writes. `TopLevelValue` reads the highest layer first (`internal/configengine/layers.go:721`), so the local value still decides.

Concrete case: a task has `run_settings` `pull_request: off` and the operator now wants `review`. The command reports success and the task still lands under `off`. One added clause would cover it: a task whose `run_settings` set the key needs `--layer local`.

**F2:** no finding. The shortened docstring and the new inline comment match the code.

Calls made (1 of 6; no throwaway repositories created):
- One `grep`/`sed` over the YAML templates, the readers of `pull_request` and `docs/overview.md:1783-1800`: my context did not show who reads the key for a beam's own landing, or whether a shipped template sets it for a profile.
