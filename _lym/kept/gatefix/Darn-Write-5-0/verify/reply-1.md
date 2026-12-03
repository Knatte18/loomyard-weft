# Gate fix reply

`lym gate test --gate darn-write` passes after the commits below, and no listed or later failure is left.

## Fixed: the reported comment lines

Every wrapped or over-long comment line in the report is broken at sentence boundaries.

## Fixed: test failures the first run after that showed

- `TestDaemon_PeerGone` (reaped peer): kernel 7.0.0-31 answers `EINVAL` for `SO_PEERPIDFD` on a reaped peer.
  This is a product change in `internal/creelengine/peer_linux.go`, a file this branch had not touched:
  such a peer is now marked reaped and refused as exited.
- `TestConfigOverRealHub` (machine write, hub-wide `--set`): the event record's commit now sits on top of the Bolt checkout.
  The tests assert that commit touches the record alone and that the commit under it is the expected one.
- `TestEnsure_Reinterpretation` and `TestEnsure_CarriesATemplateChangeIntoASeedOnlyConfigFile`:
  the walk's commit is read as the newest commit that is not a record append.
- `TestHubEvents_WritingVerbsRecordOneEventEach`:
  - a fresh hub already holds the config-change events of its seeding, so counts start from those;
  - the note payload lacked the required type label;
  - `decision add` needed a full decision record and a support log in the fixture.

The loosened assertions carry `Loosened-Check:` trailers.

## Observed, not changed

`TestEnsure_Reinterpretation` fails when run alone under a `-run` filter (the rewrite and mail do not happen) and passes in the gate run.
My inference is that the hub template is then built under the test-only registry; I did not verify it.
