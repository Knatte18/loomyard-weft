```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 change set (did it cover every member of "tests that hand-script other repository modules").

Findings left unchecked: none (F1 is the only finding; its search was rerun).

1. **MEDIUM** — `internal/farmlisten/run_test.go`: the branch's own listener rows still script the farm server by hand, and the fix did not touch them.
   - `connectFarm` does the handshake as `farmwire.RoleFarm` and writes a made-up `Hello`.
   - `AQueueReportIsRecordedUntilTheFarmLeaves` is new on this branch. It writes a made-up `farmwire.QueueReport` (`RunID: 7`, `Tier: "tier1"`), which is farmserve's output.
   - `ASecondFarmIsClosedAndRecordedAsRefused` was rewritten on this branch over two such farm ends.
   - This is the same shape as the removed `scriptedFarm` and `socketFarm`, against `PATTERN-test-stand-ins`. The review's list did not name it.
   - A real route now exists: `farmkit.ConnectFarm` gives a real server, and a second server or a held lease provokes both states. `socket_integration_linux_test.go` already waits on real queue reports through `holds()`.

2. **LOW** — `internal/testkit/farmkit/farmkit.go`, `Pairing` and the package doc "It holds no stand-in":
   - `Pairing` writes a `farmwire.Pairing` by hand, with `Hub: "hub"` and `SHA256` of repeated "a". In production gatecli's pair command produces that record.
   - `PATTERN-test-stand-ins` says a kit holds no stand-in for a module, and that a test never hand-writes another module's records.
   - gatecli's `farmRig.startServer` now takes it too, although gatecli is the module that owns the real writer.

3. **LOW** — the shared-support set is only partly moved to the kit. The review's fix says support two packages share goes in a kit. These still build the same pairing literal themselves instead of calling `farmkit.Pairing`:
   - `internal/farmlisten/server_linux_test.go` (`TestServerDialsTheNextCandidateAndFollowsAMovedListener`)
   - `startServer` in `internal/gatecli/farm_integration_linux_test.go` (`TestFarmListenAuthenticatesTheFarm`)

Tool calls:
- `git diff <merge-base> HEAD` filtered for stand-in shapes across the branch's test files and testkit: my context held only the files the fixer read, not the branch-wide set.
- `git diff <merge-base> HEAD` of `run_test.go`, `report_test.go`, `pairing_test.go`, `runlog_test.go` and `pool_test.go`: my context did not show which of their rows the branch added.
