# Gate fix reply

## Fixed

`internal/areaengine.TestNarrowKeepsOnlyTheSessionsFolders` failed because `Narrow` lists `/proc/self/fd` to close inherited descriptors.
The test's child restricted itself to a hub-only domain first, so that listing was denied.
An area's ruleset grants read of `/proc`, so the test's hub rules now grant it as well (`internal/areaengine/restrict_linux_test.go`).
Product code is unchanged.
Committed as `fix: grant the narrowing test's hub domain read of /proc, as an area does`.

## Left, not listed in the report and not caused by my edit

`lym gate test --gate darn-write` still reports two guard tier0 failures in files this fix did not touch:

- `internal/lymcwd` `TestEnforcement_BoltDirNameDeclaredOnce`: the Bolt directory name is spelled in `internal/areaengine/session_test.go` lines 76, 80, 92 and 95.
- `internal/lymcwd` `TestEnforcement_FabricVocabulary/tree-scan`: bare weft/warp tokens in `internal/areacli/session.go`, `internal/areaengine/session.go` and `internal/areaengine/session_test.go`.

Both come from the darn writer's session work, and the right fix (a named constant, or a different spelling, or an owner-set entry) is a choice the record does not make.
