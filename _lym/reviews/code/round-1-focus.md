---
round: 1
focus:
  - "internal/kwinplace/planner.go `StandInAnchor` and `firstHubHome`: does the new hub-home fallback pick a desktop that is right when the parent's place is unknown, and can a hub home that is full or stale make the plan skip or misplace a window? Check the `Counted` path against `Plan`'s `start++` for the `next` mode."
  - "internal/kwinplace/planner.go `Plan`: do the changed start-index rules (anchor not in the desktop list falls back to the current desktop, `AnchorCounted` suppressing the step) keep every prior case intact for prime windows, the `next` and other modes, and a home that exists? Is `firstHubHome` consistent with `hubWindowsOn` on which entries count as the hub's?"
  - "internal/kwinplace/flow.go `placeLocked`: the new anchor tuple and `AnchorCounted` pass-through. Is the `StandInAnchor` fallback reached only where it was before, and does the new `logger.Info` line carry no value that can panic or leak, e.g. on a zero plan?"
  - "The decision record's Goal asks for three things: find why B3 was skipped, fill the first desktop with room before spilling, and log the choice and its reason in the run's trace. Does the diff make each, and does the placement child's trace (internal/reedcli/placewindowchild.go `SetDurableSinkDir` move) really land in the run's worktree logs, including the unresolved-worktree branch?"
  - "Tests (planner_test.go, recordings_test.go, placewindowchild_integration_test.go): is there a test over a recorded desktop layout with room that fails on the old code? Apply the rubric's test-economy rules: duplicates, tautological expected values, and any assertion widened or removed from a test that exists at the review base."
  - "The commit range's `Root-Cause:` trailer on 7e0fef46d: does it name the defect the diff removes? Check the change description at _lym/landing/summary.md claim by claim, including its `## Merge danger` door and blast radius against what the diff changes, and doc comments and internal/kwinplace/doc.go for any stale statement about the current-desktop fallback."
---

Seed focus for round 1, drawn from the diff stat, commit messages and the board-entry goal.
The decision record holds only its Goal, so the board entry is the measuring stick.
