# Test farm servers share one toolchain per test binary

`gatecli-farm-shared-toolchain` · Task · enhancement, gate, farm, testkit

Depends on: [`farm-test-apt-lock-denied`](design-farm-test-apt-lock-denied.md), [`farm-rootmode-test-apt-lock`](design-farm-rootmode-test-apt-lock.md)

## Seen (2026-12-04, gatecli-farm-tests-cost Code-Bouncer round 1, F1)

`gatecli-farm-tests-cost` merged the farm flows of `internal/gatecli` onto one live farm, so the module fetch runs once per package.
The tests that keep a farm of their own (life cycle, authentication, stalled client, farm status, .NET) each still pay the toolchain send and a cold build.
`internal/gatecli/farmrun_integration_linux_test.go` notes that a second server on the first server's test root would sweep the Go distribution that server is still unpacking.

## Idea

Let the farm servers one test binary starts share one toolchain and build store, made once per binary, with a farmserve guarantee that one server never sweeps a distribution another is unpacking.
Measure the own-farm tests before and after in one whole tier2 run of `./internal/gatecli` each.
