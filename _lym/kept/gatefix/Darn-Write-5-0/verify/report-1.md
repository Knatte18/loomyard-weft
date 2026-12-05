The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/area-host-exits/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/areaengine.TestClient/UnknownVerbIsRefused:
internal/areaengine/client_linux_test.go:137: Call(window) = {OK:true Refusal: Cgroup: Rules:[] TmuxSocketDir: RelayStatus:} with 1 handler calls; want a refusal and none
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "boot"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "attach-scope"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "cap-memory"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "kill-scope"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "slack-relay"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "lym area stop"
internal/areaengine/client_linux_test.go:141: Call(window) refusal = ""; want it to name "lym area start"

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
