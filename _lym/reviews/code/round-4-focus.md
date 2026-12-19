---
round: 4
focus:
  - "internal/boardengine/originreconcile_integration_test.go, TestReconcileOrigin_EndedRuns and its hub-scope, run-scope and Bolt replay subtests, and any other test the diff touches in internal/boardengine that calls boardkit.InstallReplay: does each test take its hub copies (hubforge.CopyRegistered, newReconcileHub) before installing the process-global replayers, as the Hub fixtures section of PATTERN-test-isolation asks, and does each still install them before its first reconcile?"
  - "internal/boardengine/ownerset_integration_test.go, buildOwnerFixture, newOwnerFixture and the owner template, with newBareRemote in internal/boardengine/sync_integration_test.go: is each directory and bare-remote name written in one place, as the Named constants rule of PATTERN-code-conventions asks, and do the copied fixture's paths and origin URL point inside the copy?"
---
