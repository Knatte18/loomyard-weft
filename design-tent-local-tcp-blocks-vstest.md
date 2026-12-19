# A tent denies local TCP, so no .NET test runs in it

`tent-local-tcp-blocks-vstest` · Task · bug, shuttle · running · Code-Burler-Review

The shipped agent policy in `internal/tenting/agentpolicy/grants.yaml` sets `network.local_tcp: deny`.
vstest's test host binds a loopback socket to talk to its runner, and the tent denies the bind with `SocketException` 13,
so tier0 in a tented Darn-Write on `cs` ran no tests (run cs-quantity-isnegative, 2026-12-18).
Under the older policy, cs-quantity-iszero's tests passed in a tent on 2026-12-17.

A fix lets a tented start bind and connect on loopback for the language rows that need it, at least C#,
without opening other local TCP.
