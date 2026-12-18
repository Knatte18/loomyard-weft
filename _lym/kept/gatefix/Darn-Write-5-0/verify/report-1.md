The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-slots-from-approval/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/lymnet/farmserve.TestSocketWithAFarm/AnApprovalThatRaisesTheSumGrowsThePoolAndGrantsTheLeaseThatWaited:
listenersocket_integration_linux_test.go:298: state never held what the test waits for; last = {PID:19212 Address:127.0.0.1:35961 TokenSHA256:72cd6e8422c407fb6d098690f1130b7ded7ec2f7f5e1d30bd9d521f015363793 Started:2026-12-18 11:02:06.52412559 +0000 UTC BindCause: Farms:[{Machine:farm-test-machi...
farmkit.go:316: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
