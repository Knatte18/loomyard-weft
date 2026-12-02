---
round: 2
focus:
  - "internal/hubreconcile/walk.go#reconcileHubWide and internal/configengine/newerbuild.go#RefusalOfNewerBuild: settle whether the build that last committed the hub-wide config is named as soon as that commit lands, including when the walk of the pairs is skipped or fails afterwards, and whether the loom step's in-process read of the verify command halts as build-skew rather than producer-hard-failure in that window."
  - "internal/gatecli/run.go (the KeepLimits call and the ConfigRefusalLine print) and internal/gatecli/test_integration_test.go: settle whether a test would fail if either wiring were deleted."
  - "internal/gateslot/config.go#LoadConfig: settle whether a refusal classed as a newer-build skew carries only the run-the-current-binary way forward, with no config fix."
  - "internal/gateslot/pool.go#readLimits: settle whether the kept-limits fallback warns once per failure run rather than on every acquire attempt."
---

The remaining findings were docs, a stencil and the change description; check them only as part of the ordinary diff read.
