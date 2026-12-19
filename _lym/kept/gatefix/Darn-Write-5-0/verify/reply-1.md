## Fixed

- `cmd/lym`, leftover `lym loom pusher`: `TestBinary_RunsFabricVerbsWithTheSeamsInstalled` now calls `testmain.KillPushersOnCleanup` on its hub.
  Committed as `fix: kill the board pusher the built-binary fabric test leaves running`.
  `lym gate test --gate darn-write` then exited 0.

## Left, not in the report

- `cmd/lym` `TestCheckedCallInvariant_RawSitesMarkedAndPinned` (`cmd/lym/checkedcall_test.go:116`) fails under `lym gate test ./cmd/lym`:
  `internal/gitrepo: found 6 raw site(s), pinned at 5`.
  My edit did not cause it.
  The branch adds a `//gitexec:raw` marker in `internal/gitrepo` (in the diff from `e44be096b`), apparently with the combined fetch of commit `9e3094ab0`.
  The `darn-write` gate skips this test, so its pass does not cover it.
  To clear it: raise the `internal/gitrepo` entry in `checkedCallPinnedRawSites` if the new raw site is deliberate, or make that call a checked one.
