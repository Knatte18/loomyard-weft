---
round: 1
focus:
  - "Scope against the answer key: the goal lists six recurring tests and says TestArea and TestRunnerMode first; the diff touches TestArea, TestModule_RelaysAQuestionThroughTheOrch and TestGateTest_DetachedRun_FrontLifeCycle only. Settle whether TestRunnerMode (internal/farmserve), TestFarmFlowsOnOneLiveFarm and TestSmokeProviderlessHubFlows are left unaddressed without any recorded departure, and whether the record (empty Scope and Decisions) leaves that open."
  - "internal/areacli/area_test.go newAreaRig: does FABRIC_SKIP_PUSH on h.env remove the pusher on every host-side path before `lym area start` (including runs that use a different env slice, such as the withSecrets clone and rig.env), and is the early return on a failed start step a real root-cause fix rather than a loosened check?"
  - "internal/autonomyengine/module_test.go stepUntilUnanswered: the old sweepStep waited for the sweep to rearm, the new helper steps by every wait isSweepWait accepts until the event shows. Settle whether the unified loop still checks what the third-forward step claims (holder gone confirmed by the sweep) and whether any race remains where the clock steps past a wait that is not the sweep's; also whether the deferred stop/stopped join behaves if awaitEvent fails the test."
  - "internal/gatecli/detachfront_integration_test.go passed-lease step: with a one-minute grace and a manual expireLease, does the step still test that a passed lease abandons the run and frees its slot, and are the removed leaseCap and abandonGrace constants unused elsewhere; is expireLease called at a point where the tier is known to be running?"
  - "Commit messages and departures: each message names its root cause; check that the claims (pusher outliving the verb, missed sweep arming, lease passing before the tier ran) match the code changed, and that the comments added follow the repository's comment conventions."
---

Seed focus from reading the diff against the record's Goal. The record has no decisions or rulings.
