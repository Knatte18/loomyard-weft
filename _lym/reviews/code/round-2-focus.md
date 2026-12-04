---
round: 2
focus:
  - "In internal/gatecli/farmattempt.go, `runFarmAttempt` turns a farm Go toolchain fault into a no-verdict record through `toolchainCrash` and `markToolchainCrash`: settle whether a test in internal/gatecli reaches that call site and pins the no-verdict outcome, the record's `Host` and its `ToolchainCrash` flag."
  - "In internal/gatecli/farmattempt.go, `toolchainCrash` pairs a fault marker with a toolchain frame: settle whether the frame is tied to the fault's own trace, or whether a marker and a frame in unrelated parts of one tier log read as a crash."
  - "In internal/gatecli/farmattempt.go, `markToolchainCrash` and `noVerdictResult` each build a no-verdict record: settle whether the two leave the same record shape, including the test counts and `Launches`."
---

Focus entries restate the sites the round-1 review touched, without pre-stating a verdict.
