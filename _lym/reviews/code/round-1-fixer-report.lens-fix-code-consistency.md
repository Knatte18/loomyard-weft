```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix change set for agreement with its surroundings (lens fix-code-consistency).

Sets left unchecked: none.

Findings:

1. **MEDIUM**: `lymnet/farmwire/runmessages.go:256`, "An update hold lasts until the holders end."
   - **Problem:** the code does not hold this. An update hold stays after the holders have ended, and it can also lift while they still run.
   - **Evidence:** `grantHeads` (`lymnet/farmserve/scheduler.go:331-339`) sets `s.hold = s.update` and returns for as long as `s.update != ""`, whatever the holder count. With no holders it only closes `updateIdle`, which starts the update. The hold clears only in `endUpdateHold` (`scheduler.go:434-438`, called at `update.go:447` when an update is given up) or when the server restarts as the new build.
   - **Accurate wording:** an update hold lasts until the update takes over or is given up.

2. **MEDIUM**: `lymnet/farmserve/trim.go:159`, "A live trim keeps a build cache file whose modification time a run set before the check just ahead of its removal."
   - **Problem:** the rewrite dropped the lower time bound, so the sentence now covers any time a run ever set, including hours before the listing. The code removes such a file.
   - **Evidence:** `usedSince` (`trim.go:202-204`) keeps a file only when `!info.ModTime().Before(unusedSince)`, or when the stat fails. The review's proposed text had "after the items were listed, and before its check", which keeps the lower bound.

Extra tool calls:
1. Searched `lymnet`, `internal/gate*`, `docs`, `contracts` and `_lym/landing` for twins of the hold, trim and description wording, because my context had only a `.go` search.
2. Read the update-hold lifetime in `update.go` and `installedrelease.go` and the hold comments in `chooser.go`, because my context lacked those spans.
