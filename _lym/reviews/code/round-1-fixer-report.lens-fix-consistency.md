```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-round change set for twins and cross-references left stale (lens fix-consistency).

- **LOW** — `internal/machinecli/cli.go:39,57,59` (and the `Long` text at 159, 176, 208). The `deps` field comments for `hubs`, `liveHubEntries` and `lookupHub` still say "the machine record". F19 rewrote the same wording in `internal/machinecli/hubs.go` as "the records of hubs", so the interface comments now disagree with the functions behind them. These readers go through `hubregistry.Records.Live` and `Lookup`, which read the machine record and the area registry. The F19 fix only named `hubs.go` and `wiring.go`, so the `cli.go` twins were left as they were.
- **LOW** — `internal/slackcli/cli.go:340,345`. `endLiveRelays` says it ends the relay of each hub "the machine record lists". It sits beside `liveHubGeometries`, whose doc F19 changed to "the records of hubs". Area hubs now come through the same `Live` call, so the comment is stale in the same way.
- **LOW** — `internal/creelcli/hubsverb.go:1`. The header says the verb "lists the hubs of the machine record". The verb's own `Long` text and `Live()` already cover the area registry. This is the same stale twin as the two above.
- **LOW** — `_lym/landing/summary.md`, "Design decisions", the tests bullet. It still says the inside test runs "over a fake `/proc` tree of recorded file formats". After the fix, the status files and the non-area cgroup files are recordings, but every area-scope and deleted-scope cgroup file is still written by hand, as `inside_test.go`'s own const comment says. The bullet also doesn't mention that the exited-sender helper now runs from `TestMain`, not from a test function. Evidence: `inside_test.go` consts `cgroupOfPaneScope`, `cgroupOfDeletedScope`, `cgroupOfOtherAreaScope` and `cgroupOfOtherAreaDeletedScope`.

Checked and consistent:
- No reference to `TestHelperConnect`, `helperSocketEnv` or `areaengine`'s `configDirName` remains. The `configDirName` hits in the grep are in `configengine`, which is unrelated.
- The `doc.go` sentence on the user's lym config directory and the `TestAreaFilePath` expectation agree with the new `AreaFilePath` signature.

Tool calls (2 of 6):
1. `grep` for `TestHelperConnect`, `helperSocketEnv`, `configDirName` and `os.UserConfigDir` over `internal`, `docs` and the pattern files. My context did not show the whole repository, so this checked for leftover references to the removed symbols.
2. `grep` for "machine record" in `creelcli/hubsverb.go`, `machinecli/cli.go` and `slackcli`. My context did not show the F19 twins outside the files the review named.
