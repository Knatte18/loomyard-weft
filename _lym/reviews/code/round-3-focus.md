---
round: 3
focus:
  - "internal/farmlisten/run_test.go, TestRunToolchainAdmission: does the test wait for the listener to hold the farm (hub.hold in internal/farmlisten/accept.go) before it asks for a lease, so no lease is refused with no farm connected under load?"
  - "internal/farmlisten/uvlock_test.go and TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks: is every uv.lock a test uses a recording or a cut of one with its source named in internal/farmlisten/testdata/uvlock/README.md, and none written by hand, as PATTERN-test-stand-ins requires?"
  - "internal/farmlisten TestReachedWheels: do the rows that hold reachedPackages' extras and project-group rules, and pythonTagFits' pyNM rule, still fail when that branch is broken, after any lock they read changed?"
---

Both questions follow from the round-2 fixes, which a fresh reviewer has not seen.
