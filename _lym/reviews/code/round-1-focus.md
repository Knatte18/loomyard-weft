---
round: 1
focus:
  - "internal/dobbyengine/loop_test.go, TestRun_FreshStartRespawnsTheChildOfACutRun: does the test really exercise the claim that a fresh start resumes a cut run? Check that the stubbed InnerRunDeps (dead driver, spawn confirmed under pid 1) and the real battenshed.NewInnerRun row would fail if the resume were broken, and that the test would not pass with the spawn confirmation or dead-driver setup removed."
  - "Same test: does the setup match what a hub stop leaves behind (batten running at Run-Shed, child running, driver dead, spawn confirmed by the cut pass only)? Check the fixed pid '1' against how the real spawn-confirmed file is read, and whether the assertion on continue flags [false] and one child spawn pins the behaviour the record names."
  - "Same test: check it against the repo's test conventions (tiergate.Require, t.Parallel, shared newLoopHarness, helpers h.run and h.noticed, file header comment, error message style) and test economy; does it duplicate an existing loop test?"
  - "Scope against the decision record: the record says no bug fixed, one test, no production change. Confirm the diff touches only the test file and the commit message states the no-production-change departure faithfully."
---

Single-commit, test-only diff; focus is on whether the new test is a real pin and fits repo conventions.
