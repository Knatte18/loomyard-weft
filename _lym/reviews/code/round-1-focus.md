---
round: 1
focus:
  - "internal/slackcli/wiring.go, startCreelForAreaRelay and c.ensure: trace every in-area path that ends with a relay running outside the area (`start`, `away`, the supervisor presence path, any other caller of the relay) and settle whether each one starts the hub's creel daemon first, in an order that works."
  - "internal/slackcli/wiring.go: c.ensure now asks whether the process is inside an area. Settle which callers outside an area, on every supported platform, reach it, and what a failure of that question or of the daemon start does to each."
  - "internal/creelcli/goclient.go StartHubDaemon and internal/creelengine/client.go Reach: settle how a connection closed with no request and a client with an empty claim behave against the daemon and its identity checks, and whether the doc comments match that."
  - "internal/areacli/area_test.go: for each changed probe, grant and fixture (the supervisor-socket bind, the creel directory's write and bind probes, the area file's Write grant, the rig's ~/.gitconfig and credential helper, config gate run from a pane, creel log in place of creel hubs), settle whether the subtest still checks what its name and comments state, and whether any check is widened or removed without what the rubric's loosened-checks rule asks."
  - "Product fault and its proof: the amended board entry asks each fix to carry a test that failed before it, and AwayFromAPaneSetsPresenceThroughTheSupervisor is the one named. Settle whether it pins the daemon-down case deterministically, and whether the range's commit trailers meet the rubric's rules for a bug fix."
  - "Completeness against the amended board entry: settle whether every area test that skipped below ABI 9 was accounted for through its tier, including any outside internal/areacli, and whether the Landlock-only-in-a-child-process decision holds for what the diff touches."
  - "_lym/landing/summary.md, commit messages and docs/research: check the claims and figures (subtest counts, run times, probe results, the cause attributed to most failures, the blast-radius word) against the diff and the rubric's measurement, agreement and tooling-name rules."
---

Seed focus for round 1, drawn from the decision record, the change description, the range's commits and the diff.
