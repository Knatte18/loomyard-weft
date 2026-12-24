```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer applied as proposed (F1–F6). One finding, LOW.

**LOW: F2, the new default case of `(*ErrRemoteLeftover).Error` (`internal/fabricengine/remoteleftover.go`)**

To clear one leftover task branch, the text now says to run `lym fabric cleanup --apply --remote`, and describes it only as deleting "landed leftover task branches on origin".

The verb sweeps the whole hub. Its help in `internal/fabriccli/fabric.go` says `--apply` deletes every weft branch whose warp sibling is gone. With `--remote` it also deletes their copies on the weft remote, "irreversibly and visibly to every other clone", including archived origin-only branches.

So someone refused on one slug by `add` is sent to delete other slugs' records branches, with nothing in the text saying so. The same help offers a dry run (`lym fabric cleanup --remote`). Naming that run first, or saying the sweep covers the whole hub, would close this.

I built no breaking case for F1, F3, F4, F5 or F6:
- **F1:** the hand push is still there as the fallback wherever the re-run does not reach the tag. The search of test files turned up no other assertion that depends on the old order.

Outside my lens: the `git push origin --delete` texts name no directory. F3's "run it exactly as the text gives it" therefore leaves the orch to pick the repository. This was already true of those texts before the fix.

Tool calls:
1. One Bash call reading the `cleanup` help in `fabric.go`, the callers of `RawPushOwner` and `PushStep`, the leftover handling in `battencli/wire.go`, and a test search for the old order. My context did not hold any of these.

No throwaway repositories created.
