---
round: 2
focus:
  - "internal/gatecli test files: for every subtest that measures elapsed time with a clock such as `time.Now()` and a bound such as `time.Minute`, settle whether the clock starts before any call that can wait for a heavy-tree unit (`holdHeavyTree`, `startGate`, `startRunner`, `rig.call`), so that a wait for a free unit counts against the bound."
  - "internal/gatecli test files that start a gate, a farm server or a stand-in test binary: settle whether each such start happens after the test has taken its heavy-tree units, including subtests that run `RunGate` in-process and subtests that build a second farm rig under a parent that holds the shared rig's units."
  - "Commits of the review range `18ba50b157d68c5dd86c09045a3ea28761b7ec11..HEAD`: settle whether the commits that fix a defect carry a `Root-Cause:` trailer naming the defect rather than a symptom, and whether any claim of a memory improvement in a commit message or `_lym/landing/summary.md` carries before and after figures measured on the current code."
---

Round 1 found the gating clock-ordering defect in one subtest; the focus asks whether the same ordering or start-before-hold pattern survives elsewhere in the package.
