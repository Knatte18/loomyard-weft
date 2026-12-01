---
round: 1
focus:
  - "internal/beamsetting, internal/configreg, internal/hubgeom/tasksetting.go, internal/dobbyengine/tasksetting.go: does any layer or run_settings path still accept or write merge-in, and does a refused value name review, off and trail?"
  - "internal/hubgeom and internal/dobbyengine/tasksetting.go: does the merge-task mark answer merge-in for a beam's merge task alone, and does lym beam merge-parent still land that task by a true merge?"
  - "lym config reconcile (internal/hubreconcile, internal/configreg): does it flag a worktree beam.yaml still holding merge-in, and does the legacy board carry no longer write it?"
  - "internal/beamcli/land.go, cli.go, internal/dobbyengine/land.go, reinterpret.go, state.go: under parent mode review, does lym beam ready open or update the beam PR and wait until the operator approves at the beam's head or merges it, and do trail and off still land at once?"
  - "internal/dobbyengine/land.go and reinterpret.go: failure paths of the wait, such as a stale approval at an older head, a PR GitHub blocks for owed approval, a closed PR, a repeated notice, and how lym beam land ends the wait."
  - "Help text of ready and land (internal/beamcli/cli.go, doc.go) and contracts/orchrole docs: do they state when each verb merges the beam into its parent, as the board entry's proposal item 3 asks, and do any of them name the tooling in a repository document?"
  - "Scope against the board entry: the entry's proposal item 2 (rename or add a verb that says it merges) against the added lym beam land; and any diff change the entry does not license."
  - "Tests in internal/beamcli/land_test.go, internal/dobbyengine/*_test.go and configreg tests: any assertion loosened or removed, tautological expected values, duplicated coverage, and behavior added with no test."
  - "Commit trailers: does each Root-Cause trailer name the defect the diff removes?"
---

Seed focus drawn from the board entry in the decision record (merge-in removal, review-mode wait for the beam PR) and the diff stat and commit messages of the range.
