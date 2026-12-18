---
round: 2
focus:
  - "pattern/PATTERN-test-isolation.md, the bullet that bans os/exec in non-test files under internal/testkit/ with per-kit exemptions: does its text now admit internal/testkit/execkit, which imports os/exec, matching kitMayImport in internal/testkit/enforcement_test.go and internal/testkit/doc.go?"
  - "internal/dobbyengine/loop_test.go, the lock hold used by the two re-exec subtests: does the hold stay past lock.ProbeGrace (internal/lock/lock.go) by a real margin and still pass the tier0 time.Sleep scan in cmd/lym/tierpurity_test.go?"
  - "pattern/PATTERN-test-speed.md (the tier0 bar near line 123, the coverage scan's out-of-process list near line 413, and the execkit bullet near line 342) and internal/testkit/doc.go: do they state the execkit forms the scans take and the internal/proc in-package exception caused by the execkit to costkit to proc import cycle?"
  - "PATTERN.md, the PATTERN-test-speed entry: does the text outside the new kit clause match the merge base 46dab74f33b19ec579e7854b9dbb84636de3f547, and does the entry stay within its length cap?"
---

Round 2 re-checks the sites changed to fix round 1.
