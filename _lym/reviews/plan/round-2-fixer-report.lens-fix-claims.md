```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD.

No findings.

Every claim I checked holds:
- **Card 18, test name:** `TestHubDirectory` is the test that contains the Startable subtest at `internal/creelcli/hubdirectory_test.go:176`. The test function starts at :79.
- **Card 18, when `Startable` answers true:** `Startable` returns true when `registryErr != nil` (`internal/creelcli/hubdirectory.go:143`). That error is the per-user state directory failing to open (:28, :59). It also returns true when `Find` finds no entry, which is the window after an area file is written and before a registry entry exists (:146-147).
- **Card 18, the child's directory:** `spawnDaemon` sets `cmd.Dir = hubPath` (`internal/creelcli/spawn.go:67`), so a daemon it starts would run from the hub.
- **Card 22, `OpenLayer` field:** `walkNil` reports a nil `reflect.Pointer` unless `nilLegal` lists its dotted path (`internal/testkit/envkit/envkit.go:946-955`). The path it reports for the new field is `ConfigDirs.OpenLayer`, which is the row the fix adds. A pointer field keeps `Dirs` comparable, as `Local *LocalDocuments` already does (`internal/configengine/layers.go:35`).
- **Overview, "widened by cards 14 to 17, 21 and 23":** the parent's grep shows cards 14, 15, 16, 17, 21 and 23 all name `TestArea`.

Tool calls:
1. A grep of `hubdirectory_test.go`, `spawn.go`, the `walkNil` kinds and `registryErr`. My context had no record of the test function's name, the body of `spawnDaemon`, or how `registryErr` gets set.
2. `envkit.go:940-985`, the body of `walkNil`. My context did not show how it treats a nil pointer field.

I created no throwaway repositories.
