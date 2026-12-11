Task: challenge the F16 proposal, which the fixer carried out as proposed in cards 2 and 5.

**MEDIUM — the `afterPull` hook cannot run after the first pull**
- Changed text: card 5 step 2, "run by the existing `runBoardPull` … `NewBolt(action.Path).Pull(env.sync, env.rec)` … the `afterPull` hook runs after it when set".
- `runBoardPull` (`internal/fabricengine/hubpull.go:98`) builds a fresh `NewBolt(action.Path)`. The hooks sit in the `squash` field of the test's own `Bolt`, so that fresh `Bolt` never sees them. Nothing in the rewritten plan says where the hook is called. The old reader called it from `b`.
- Concrete case: the Diverged row's `afterPull` hook commits one board file in the first clone. It never fires, so `Squash` meets no divergence and the test cannot reach `BoltSquashFailed`.
- Fix to carry: add a squash-specific pull runner that calls `b.Pull` and then `afterPull`, or have the rule list a distinct action kind for it. Alternatively, put the hook in a closure on `env`.

**LOW — the owed push and the first pull are not tied to the same `Bolt` checkout**
- Changed text: card 5 step 2 and `runBoltSquashOwedPush`.
- The runner builds `NewBolt(action.Path)`, but the owed push has no `Path`. Card 2 gives `Action` no field for it, and `Path` is set only on the pull. The rule gets the board path from `BoltSquashFacts`, so card 2 must say the owed-push action also carries `Path` set to it. Neither card does.

**LOW — the closing pull's failure is not caught by `runRule`**
- Changed text: card 2 closing-pull bullet and card 5 step 7.
- `runBoardPull` returns `err` from `Pull` as the runner error. I did not read how the executor handles a failed action's error.
  - If a runner error aborts `runRule`, the "landed push is squashed whatever the closing pull answers" row is unreachable.
  - If it only classifies, the plan holds.
- I read `runRule` only up to line 116. The action-running branch is not covered.

Calls made:
1. `grep -n "func runRule" -A 70 internal/fabricengine/*.go`: to see how the executor treats action lists and errors. My context lacked `executor.go`, and it showed only the head of `runRule`.
