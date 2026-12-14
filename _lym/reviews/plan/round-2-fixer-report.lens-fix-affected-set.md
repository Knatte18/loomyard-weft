```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes cover every member of each finding's set (the `fix-affected-set` lens).

Unchecked findings: none.

No findings.

- **F18:** `newRelay` is the only lease entry that needed the `BuildDown` refusal, and card 2 adds it next to `DownReason`.
- **F19:** `releaseStore.store` is the only step that makes a release running while the server keeps serving, and `serveRuns` has one caller (`dial.go:202`). The pinning listener in card 5 step 1 can install with no installed-plugins record, since `mirrorPlugin` leaves the plugin alone then.
- **F20:** `RecordPlugin` and `Plugin` are the only places in the cards where the kit answers for Claude Code's record, and no card still passes the dropped `ref` argument.
- **F21:** the paths that put another machine's `lym` on a farm without verification are the start script's fetch or bootstrap and the old update frames. Card 8 now names both.

Tool calls made:
1. Grep for `ReleaseDown` and `.Down` readers: my context lacked the full list of consumers.
2. Grep for bootstrap sites: I needed every other path that installs a `lym`.
3. Grep over the plan cards for the record kit, `joinHub` and receivers: the edited cards' other references needed one search.
4. Read `Decide`, `mirrorPlugin` and the `serveRuns` callers: my context lacked whether a pin-only listener installs.
5. Grep `pair.go` for copy and fetch sites: my context lacked whether pairing installs `lym` some other way.

I created no throwaway repositories.
