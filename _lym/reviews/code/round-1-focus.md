---
round: 1
focus:
  - "internal/gatecli/detachfront_integration_test.go, the join step of TestGateTest_DetachedRun_FrontLifeCycle: the cap is now time.Until(first.Deadline) + joinMargin (10 x 50 ms). The removed joinCap comment said the joining call must outlast the first call's deadline plus its grace. Does the new cap still cover that grace, and does a 500 ms margin hold on a loaded machine, where the runner may read the renewed lease late? Also check whether the cap can come out short or zero once the deadline has nearly passed."
  - "internal/gatecli/test_integration_test.go:1095, the timeout row of TestGateTest_LiveFlowsOverOneHub: the unit drops from 3s to 1s and the comment loses 'under a loaded machine'. The stand-in must start and record itself before the timeout kills it. Is that a real-time race that pattern/PATTERN-test-speed.md forbids for a step that must not time out? Does the goal's rule 'a unit it reaches at once' fit this row?"
  - "Scope against the goal's 'the 4 s join cap and the 3 s and 1 s timeouts ... and the flows like them': joinGrace = \"3s\" in detachfront_integration_test.go is unchanged, and so are the other held-unit flows (scopes_integration_test.go:908, test_integration_test.go:1054). Did the change shorten every wait the goal names, and does it say why it kept any of them?"
  - "internal/gatecli/tierrun_test.go TestRunBuild: check that the one-minute unit cannot make a row that should pass slow, or a crash-rerun row hang, and that BuildTimeoutLine(unit) still checks the right line on each row. Also check whether the Loosened-Check trailer names the loosening correctly and in the format the repository expects."
  - "The change description and the measurement: the goal asks for two tier1 calls before and two after, with --gate set to the task key and the hub's gate status read before each call, and the figures in the change description. No commit message carries figures. Are there measured figures anywhere? Do the report's new outcome and status: acted-on, and the README line, claim more than was measured?"
  - "The //lym:only parent-align finalize marks on the four farm-rig tests and the new bullet in pattern/PATTERN-test-speed.md: are these exactly the four rig tests the report names, and are the five light farm tests left unmarked? Is the directive placed where the parser reads it (a doc comment block, after a // line)? Does the new PATTERN bullet keep to the file's wording and stencil conventions?"
---

The decision record has only a Goal section: no rulings, scope or acceptance criteria, so the Goal text is the whole answer key.
The diff is small: three commits covering test files, one PATTERN bullet and the report's status.
Most of the risk is in the timing changes (the join cap and the 1 s unit), each of which could bring back the loaded-machine flake the goal is meant to remove.
The rest is the missing before-and-after figures.
