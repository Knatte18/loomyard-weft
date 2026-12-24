All listed failures are fixed and committed.
`lym gate test --gate darn-guards` and `--gate darn-write` pass, and `lym loom lint-comments` reports nothing.

- `TestCheckedCallInvariant_RawSitesMarkedAndPinned`: the match was not a git call, since `keeper.run(` contains the scanned token.
  Renamed the method `serverKeeper.run` to `keep`; behaviour is unchanged.
- `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`:
  - `internal/gatecli/pair.go`: the listener drain wait now lives in `internal/gatecli/farmlistenerstart.go`.
    Updated the list entry, and the file named in that wait's bullet in `pattern/PATTERN-daemon-wakeups.md`; no rule changed.
  - `lymnet/farmlisten/deploy.go`: removed the list entry for the deleted file.
  - `lymnet/farmserve/entry.go` 200 ms poll: annotated `//lym:one-shot`, since `farmServerBound` ends the wait.
    The bound is two minutes, so the one-minute exemption does not cover it.
- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`: deleted `lymrelease.CheckParts`, which had no caller and no test.
