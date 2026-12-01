---
round: 3
focus:
  - "internal/testkit/lymbin/farm_linux.go and its callers: check that every test starts a farm server only through lymbin.StartFarm, with no second exported start, and that the row ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers still reaches the refuse-then-retry branch of runSession.startRunner when the server holds CAP_SYS_RESOURCE."
  - "cmd/lymfarm/main.go, internal/farmserve/serve.go, launch.go, connection.go and runsession.go: check that no test-only flag or option still forces the shared-user-namespace fallback, so a runner takes the server's namespace only when the kernel refuses the nested one."
  - "internal/gatecli/farmrun_integration_linux_test.go and farmattempt_integration_linux_test.go: check that the gatecli farm rows run their runners in the nested user namespace, and that the low-free-space row still fails once the farm's free-space check is broken after its RAM root resize moves out of the run."
---

The focus follows the open keys: the single farm-server start and the removal of the shared-user-namespace test flag.
