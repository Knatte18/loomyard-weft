# Plan: Let the farm pin a release key and swap its server only to a verified, newer release

## Batches

- `01-release-wire-names`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `02-listener-reports-and-pushes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmlisten/accept.go`, `internal/farmlisten/release.go`, `internal/farmlisten/update.go`, `internal/farmlisten/update_test.go`, `internal/farmserve/update_integration_linux_test.go`, `internal/lymrelease/key.go`, `internal/testkit/releasekit/releasekit.go`
  - Pattern departures: none
  - Signature changes: plan:internal/farmlisten_test#receivePush: (t *testing.T, conn *farmwire.Conn) (farmwire.ReleaseHeld, []byte, []byte) -> (t *testing.T, conn *farmwire.Conn, afterPlugin func()) (farmwire.ReleaseHeld, []byte, []byte) (a push without lym has no last frame, so the row must stop the listener once the plugin tar is whole)
- `03-farm-pin-and-records`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmserve/release.go`, `internal/farmserve/release_test.go`, `internal/farmserve/update.go`
  - Pattern departures: none
- `04-farm-takes-pushed-release`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmserve/connection.go`, `internal/farmserve/push.go`, `internal/farmserve/release.go`, `internal/farmserve/serve_test.go`, `internal/farmserve/update.go`, `internal/farmserve/update_integration_linux_test.go`
  - Pattern departures: none
- `05-farm-offers-release`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmserve/offer.go`, `internal/farmserve/update_integration_linux_test.go`, `internal/gatecli/pair_integration_linux_test.go`
  - Pattern departures: none
- `07-repin-from-start`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmlisten/accept.go`, `internal/farmlisten/repin.go`
  - Pattern departures: none
- `08-release-docs-and-pattern`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand (test)
    cmd/lym/clitree_test.go:415: lym gate farm start: Long is 2106 bytes; the cap is 2000, so move the long page into the package doc
- github.com/Knatte18/loomyard/internal/farmserve (package)
Full log: /home/knatte/Code/loomyard-LYMHUB/farm-release-swap/.lym/verify/verify-9.log
Cards whose commits touched a failing package: 03-farm-pin-and-records, 04-farm-takes-pushed-release, 05-farm-offers-release
```

- `1b49a381eaf8f9b28277813fdb238c3502105596` fix: keep farm start's help under its cap, stream the test builds and isolate git in the release tests
