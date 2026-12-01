---
round: 2
focus:
  - "internal/dobbyengine/reinterpret.go and internal/dobbyengine/walk.go: when a renamed per-task value sits in a worktree's own beam.yaml, does the orch get one consistent notice from the hub-wide reinterpretations and the per-worktree rename, and do the doc comments say who rewrites that file?"
  - "internal/dobbyengine/hubdefaults_test.go: does some test fail if Reported stops keeping a waiting setting that the prime already sets out of the notice?"
  - "internal/hubreconcile/beamdefaults.go: while a moved key waits for the prime's upstream and the stamp stays stale, is a refused setting's line mailed once or on every walk?"
  - "git log over the review range: does each bug fix commit carry a Root-Cause: trailer naming the defect its diff removes?"
---

Focus targets the code the round-1 fixes touch, restated by site and question.
