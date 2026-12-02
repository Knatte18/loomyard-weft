---
round: 1
focus:
  - "internal/dobbyengine/starts.go: fast-lane ordering. Settle whether a fast-lane start can pass beam.max_runs, the hub cap or any hold, and whether several fast-lane projects without a run take free slots in plain queue order."
  - "internal/dobbyengine/starts.go and state.go: the dry notice. Settle whether a project whose released tasks all wait on other entries, or that has none, counts as dry, and whether the notice fires once per dry episode, survives a restart and re-arms when the project is no longer dry."
  - "internal/boardengine/task.go, store.go, replay.go, runlock.go: the lane field. Settle whether only a project carries it, whether any value but fast is refused, whether a run-held project can take a lane change, and whether replay of older records without the field still works."
  - "internal/boardcli/text.go, cli.go and boardengine/render.go: lane column in board list --text and lane in the README facts line. Settle whether a project with no lane renders cleanly and whether the column breaks existing output."
  - "Scope against the decision record: the record says the heddle fast-lane rule is removed or rewritten to point at the lane field. Settle whether the diff must carry that change, and whether any diff change goes beyond the record."
  - "internal/dobbyengine/starts_test.go and boardengine/project_test.go: apply the test economy rules. Settle whether the new tests are broad rather than per-case, and whether any expected value is computed by the code under test."
  - "Doc comments and docs/overview.md: settle whether they follow the repository's own conventions, and whether any names the tooling that wrote the change."
---

Seed focus from the record's operator decisions and the diff stat.
The commit messages claim the lane changes order only, so the cap and hold checks in `starts.go` are the main correctness question.
