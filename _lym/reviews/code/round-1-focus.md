---
round: 1
focus:
  - "`awaitChange` and `watchNearest` in internal/gatecli/test_integration_test.go, read against internal/fswatch: settle whether each wait is woken by a file event for the way its file is written (create, rename into place, a directory that appears later, a removed directory, a closed events channel, a watch error), or whether the one-second backstop can carry a wait unnoticed or the loop can spin."
  - "Every caller of `eventuallyAt`, `awaitChange`, `awaitListenerState` and `waitFarmStatus`: settle whether all that the condition reads changes with the watched names in the watched directory, including status fields such as holders, queue and liveness, and whether comments and the change description say correctly when the condition is read again."
  - "The five dropped steps (detachfront, scopes and test_integration_test.go): for each assertion removed, find the test said to assert the same behaviour and settle whether it does at the same level, or whether a path such as a live runner acting on a passed lease, a runner that never starts, env file loading inside a hub or a dotnet scope with no selected test class is left unasserted."
  - "The steps that remain in the flows the drops came from: settle whether any relied on state a dropped step left behind, and whether any helper, constant or comment that served only a dropped step still stands or now says something untrue."
  - "The change description's figures and claims: settle how the sleep-seconds cost counts waiting, and whether the reported fall measures less waiting or waiting that moved to a path the counter does not see. Check the claim that the remaining git calls sit in steps that are each the only live test of what they assert, and that no heavy test could be merged, dropped or moved to a later tier as the goal and PATTERN-test-speed ask."
  - "Poll loops and sleeps still in internal/gatecli's tests: settle whether any waits on a timer where an event is available, which the goal puts first."
---

The decision record holds only the goal, so scope is measured against that goal and PATTERN-test-speed.
The diff is test-only: new event-wait helpers and removed flow steps, so correctness of the waits and lost coverage carry most of the risk.
