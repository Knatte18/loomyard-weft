```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

- **In an area, `lym slack away` and `lym slack start` start the hub's creel daemon before they ask the supervisor for the relay** (`startCreelForAreaRelay` in `c.ensure`, `internal/slackcli/wiring.go:164-189`). Pinned by `TestArea/AwayFromAPaneSetsPresenceThroughTheSupervisor` (`internal/areacli/area_test.go:1285-1296`).
  - The daemon is down there every time. `storeSlackLogin` runs `area stop` and then `area start` before `slack away`.
  - The stop ends the area's processes, the daemon among them: `area_test.go:921` asserts no creel daemon survives a stop, and `area_test.go:925` asserts that a start leaves no socket in the creel directory.
  - So `slack away` succeeds only if its own verb starts the daemon. Without the fix, the relay's first read cannot succeed in time and the wait for it runs out, which is the failure the change description reports.
  - `slack start` goes through the same `c.ensure` seam, so the same test covers it.
- **`creelcli.StartHubDaemon` and `creelengine.Client.Reach`** (`internal/creelcli/goclient.go:68-76`, `internal/creelengine/client.go:144-152`). Pinned through the same subtest, since the fix runs through them. A missing unit test for their error paths is a single-case gap, so it is no finding.
- **The ruleset's grants on the creel directory and the supervisor socket's directory** (bind of a socket allowed, regular file refused, bind of a new socket beside the supervisor socket refused). Pinned by the reworked probes in the existing `TestArea` subtest (`area_test.go:599-601`, `655-658`). They are assertions inside an existing broad test, not new tests.
- **Test fixture changes** (git identity, Write grant for the bare origins, `creel log` in place of `creel hubs`, `lym config gate` run from a pane, the `strandName` last-line parse). These are support for the existing flow, not product behaviour, so none needs a test of its own.

**Test economy**

The diff adds no new top-level test or subtest. Every change is an assertion or fixture inside the existing `TestArea`. No narrow test should be merged into a broad one. No assertion on static prose was added. No test computes its expected value the way the code does.

**Findings:** none.

**Tool calls**

1. A grep of `internal/areacli/area_test.go` for its creel-daemon assertions, and of `internal/areacli/stop.go` and `internal/areaengine/supervisor.go` for creel handling. My context did not show whether an area stop ends the creel daemon, and that decides whether the away subtest meets a down daemon every time.

I created no throwaway repositories.
