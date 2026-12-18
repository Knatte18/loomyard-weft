# Plan: the peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join

## Batches

- `01-tailnet-status`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/tailnet/status.go`
  - Pattern departures: none
- `02-offer-public-data`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmroute_test.go`, `internal/peercli/link.go`, `internal/peercli/start_test.go`, `internal/peercli/verbs.go`, `lymnet/peerengine/offer.go`
  - Pattern departures: none
- `03-pairing-code`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/peerengine/dirs.go`, `lymnet/peerengine/pending.go`
  - Pattern departures: none
- `05-approve-from-pending`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/pending.go`, `lymnet/peerengine/record.go`, `lymnet/peerengine/start.go`
  - Pattern departures: none
- `06-package-lines-name-peer-start`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `07-hub-facts-reader`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/hubfacts.go`, `cmd/lym/hubfacts_integration_test.go`, `lymnet/peerservice/hubfacts.go`
  - Pattern departures: none
- `08-offer-exchange`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/peerservice/discovery.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/export_test.go`
  - Pattern departures: none
- `09-peer-service-discovers`: done after 2 attempt(s)
  - Files changed outside its targets: `lymnet/farmserve/peerservice.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/wsl.go`
  - Pattern departures: none
- `10-release-link`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/daemonwakeups_test.go`, `lymnet/farmserve/peerservice.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/meeting.go`, `lymnet/peerservice/meeting_integration_test.go`, `lymnet/peerservice/release.go`
  - Pattern departures: none
  - Signature changes: lymnet/peerservice#Discovery.link: (ctx context.Context, conn *farmwire.Conn, peer peerengine.Offer) error -> (ctx context.Context, conn *farmwire.Conn, peer peerengine.Offer, remote netip.Addr, dialled bool) error (the two-connection tie rule needs which side dialled, and dialling no linked peer needs its address; farmwire.Conn exposes neither)
- `11-approve-by-pairing-code`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/approve.go`, `internal/peercli/cli_test.go`, `internal/peercli/join.go`, `internal/peercli/join_test.go`, `internal/peercli/verbs.go`
  - Pattern departures: none
- `13-docs-glossary-pattern`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
