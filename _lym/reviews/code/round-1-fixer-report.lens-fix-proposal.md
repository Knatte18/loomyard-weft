```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the findings fixed as the reviewer proposed (F1, F2).

no findings

- F1: the `Root-Cause:` text matches what `0a40f7e4` shows. Before that commit, `boundAPIErrorStall` left a usage-limited turn end standing and never called the account switch. The trailer sits in the last paragraph of `fee561189`, and `%(trailers)` parses it.
- F2: "So does an account switch that takes the stall's usage limit" holds. `takeAPIErrorLimit` clears the re-send on both `limitSwitched` and `limitWaits`, and leaves it on `limitUnhandled`. The one other exit, a relaunch that finishes the run, ends the run, so the uncleared value has no effect.

Tool calls:
1. `git show 0a40f7e4` on `apierrorretry.go` and `accountrelaunch.go`, to read the pre-fix `boundAPIErrorStall` for F1's root-cause claim; my context held only the post-fix code.

No throwaway repository created.
