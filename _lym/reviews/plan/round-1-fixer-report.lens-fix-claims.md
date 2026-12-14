```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the claims in the fix's added or rewritten text against the code at HEAD.

1. **MEDIUM. Card 4, `releaseStore.store` paragraph:** "renames that into the release directory's place, so a failed store leaves the stored release as it was."
   - One rename cannot replace an existing release directory. On unix, Go's `os.Rename` errors when the new path is an existing directory, and Linux rejects a rename onto a non-empty one.
   - The step needs the old directory moved aside, the staging directory renamed in, and the old one restored if that second rename fails.
   - As written, the step cannot be carried out, and the guarantee does not follow from it. The card also leaves unstated what a cut between the two renames leaves behind.

2. **MEDIUM. Card 4, same paragraph:** "`removeUpdateLeftovers` removes a directory as it removes a file."
   - This is false at HEAD: it calls `os.Remove` (`internal/farmserve/update.go:134`), which fails on a non-empty directory and only warns. The sweep runs at server start (`internal/farmserve/serve.go:254`).
   - The function is now on card 4's Edit list, but the sentence reads as existing behaviour. It should say the sweep changes to `os.RemoveAll`.

3. **LOW. Card 6, refuse step:** "When a run exited `farmExitFailure`, the mode ran and failed its write."
   - The mode is run through `unlocked`, which returns 1 both when the lock cannot be opened or is held and when the command exits 1 (`internal/gatecli/pair.go:722-731`). `farmExitFailure` is also 1.
   - The script therefore cannot tell "a server holds the lock" (record nothing, exec serve) from "failed write" by that status. The card should name a separate lock check, such as `unlocked true` first, or a distinct status.

4. **LOW. Card 2, step 6, after the exemption was dropped:** `BuildDown` is now also set when the farm runs a newer release this machine may install.
   - The causes still listed for "the side lacking a verified release" are that this machine holds none, the farm runs none, or this is a dev build.
   - None fits a machine holding an older verified release, and "this machine holds none" would be false there.

The other claims I checked hold:
- The manifest stores the full hex `lym_sha256`, so the script's `grep` of `release_manifest` works (`internal/lymrelease/manifest.go`).
- The tier0 sum of 4.5 is right.
- The test-rig claim that the copied `lym` makes the refuse mode's directory the install directory holds (`cmd/lym/farm.go`).

Tool calls:
- Read `manifest.go`, `WritePin`/`ReadPin` in `pin.go` and the `removeUpdateLeftovers` call in `serve.go`, none of which my context held.
