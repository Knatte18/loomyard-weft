---
round: 1
focus:
  - "`internal/beamcli/autonomytoggle.go`: `stepAutonomy` now takes the worktree directory and the child's environment. Check that every caller passes both and that the production call keeps the old working directory and environment."
  - "`internal/beamcli/testmain_test.go`: TestMain clears the strand name once. Check that no remaining test relies on the variable being set, and that the tests moved to `t.Parallel` share no process-global state (env, cwd, package variables) that races."
  - "Tests that lost `t.Chdir` or `t.Setenv`: do they still check the behaviour their names and doc comments state, and is any assertion, tolerance or limit widened or removed against the base (Loosened-Check trailer)?"
  - "`dobbydeps_integration_test.go`, `dobbyintake_integration_test.go`, `dobbynoticestamp_integration_test.go`: the stale-stamp reconcile and stale-key caps tests now read a plain hub copy instead of the landing rig. Does the plain copy still exercise the same code path, so no behaviour the old tests pinned drops out of coverage?"
  - "`dobbyreexec_unix_integration_test.go`: the log poll now uses the wait helper's interval instead of a one-second sleep. Check for a missed or racy read, and that the poll has a bounded timeout."
  - "Scope against the decision record's Aim: the record asks for table-row tier0 tests of I/O-free decisions, few broad tests over one shared rig, and before/after measurements of two runs each in the change description. Does the diff make those changes, and does `_lym/landing/summary.md` carry measured figures from the current code, if it exists?"
---

Seed focus from the decision record's Goal and the two commits in the range.
The record has no Scope, Decisions or Acceptance sections, so the Goal is the measuring stick.
