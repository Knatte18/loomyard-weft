# Let a tented session use TCP on its own loopback so .NET tests run

The shipped agent policy in `internal/tenting/agentpolicy/grants.yaml` changes `network.local_tcp` from `deny` to `allow`.
vstest binds a loopback port to talk to its test host, and under `deny` Landlock refused that bind with `SocketException` 13,
so no .NET test ran in a tented session.

`go.mod` moves tenter from v0.13.0 to v0.13.1, whose lym-agent test data carries the same setting.
`TestAgentPolicy_MatchesTenterLymAgentTestData` now also asserts that `local_tcp` is `allow`.
`docs/tenter-network.md` and `docs/hub-view.md` now say that it is the host's loopback that a tented program cannot reach.

Design points:

- The setting applies to every tented start, not only to C# ones.
  It opens every TCP port on the session's own `lo`, which lies in its network namespace
  and holds none of the host's loopback services.
- The trade is that a start loses the Landlock TCP layer, which leaves the network namespace as its only network fence.
  tenter refuses `local_tcp: allow` on a start without the namespaces layer.

The change also fixes a timing fault in `lymnet/peerservice/meeting_integration_test.go`.
A timed read starts no dials while an earlier round still runs, so the test now fires the read again, one second apart,
until its effect shows.
This loosens the test: the effect it waits for may come from a later read than the first.

**Landing this is not enough on its own.**
A tented start reads the hub's approved `_tenter/grants.yaml`, not the shipped file, so an installed copy keeps `deny`.
In each hub, set `network.local_tcp: allow` in that file, keeping the hub's own additions,
and approve it from a host shell with `lym tenter approve`, under the hub's `TENTER_CONFIG_DIR`.

To check by hand after that step, as no such run is on record for this change:
run a .NET test project in a tented session and see that its tests execute.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
