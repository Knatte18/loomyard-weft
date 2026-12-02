---
round: 1
focus:
  - "Moved tests in `internal/reedengine/*_integration_test.go` against the `*_test.go` cases removed from the same package: does each moved case still assert what the removed case asserted, or did a fixup commit (`6abe712c4`) loosen an assertion, a tolerance or a wait?"
  - "Shared servers and sessions in `realtmux_helper_test.go` and the integration tests: can two tests that share a server or session leak state into one another, through session names, options, windows, panes, or a server a test kills?"
  - "Cases dropped from `fakeTmux` use: is each one moved to real tmux, or kept on `fakeTmux` for a reason the diff states; does any dropped case leave a behaviour that no test covers any more?"
  - "The change to `internal/reedengine/windoworder.go`: is it a production behaviour change, and does the answer key license it, and is a `Root-Cause:` trailer needed?"
  - "Commits `b14e0d58e`, `af66c843c`, `744cc87c7`: do the test-side fixes (session target, exec'd pane command, listing read until a killed server is gone) hide a real defect or race in the code under test instead of fixing the test?"
  - "The time cap in the answer key: does `_lym/landing/summary.md` give the tier-2 time of `internal/reedengine` before and after, with the load caveat, and does the diff plausibly stay within the 30-second growth?"
  - "`pattern/PATTERN-test-stand-ins.md` and the doc comment on what `fakeTmux` still serves: does the new text match which cases still use `fakeTmux`, and does it name the tooling that wrote the change?"
---

Seed focus drawn from the diff stat and the answer key's Goal and its two recorded measurement calls.
The answer key is a decision record alone.
