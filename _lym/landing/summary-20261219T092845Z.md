# Let a tented session bind TCP on its own loopback

vstest's test host binds a loopback TCP port to talk to its runner.
The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, set `network.local_tcp: deny`,
so tenter's Landlock TCP layer refused that bind with `SocketException` 13 and no .NET test ran inside a tent.

The policy now sets `local_tcp: allow`.
A tented start runs in a network namespace of its own,
so the allow opens TCP only on that namespace's `lo`: the host's loopback services stay out of reach.
tenter refuses `allow` on a start without the namespaces layer, so no start runs with neither fence.
The opening is policy-wide, for every language, since one policy serves a hub whatever its language;
the policy's list of what a session can still reach names it.

`go.mod` moves tenter to v0.13.1, a patch release off v0.13.0 whose lym-agent test data carries the same change and an escape test for it.
The policy stays pinned to that data,
and the pin test now also asserts `local_tcp: allow`, so a later copy of the data cannot quietly restore `deny`.
The network block in `docs/tenter-network.md`, which operators merge into the policy, carries `allow` too.

## Design decisions

- tenter v0.13.1 rather than a later release: later tenter test data also carries a per-hub agent cache placeholder,
  private-place size bounds and `required: true`, which this code cannot start under.
  The move past v0.13.1 is separate work.
- The host git policy, `internal/tenting/hostgitpolicy/grants.yaml`, keeps `local_tcp: deny`: git needs no loopback TCP.

## By hand

- Each hub copies the new `internal/tenting/agentpolicy/grants.yaml` into its `_tenter/` and approves it.
  Until then its tented sessions keep `deny`.
- Run a .NET test suite in a tented session on a C# hub, and see the tests run.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
