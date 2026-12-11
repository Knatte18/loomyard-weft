```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

The grep covered every `.go` and `.md` file outside `_lym`, `.lym` and `.scratch`.
- `releaseReplayedRaddleParts` has one caller, `internal/boardengine/replay.go:615`. It passes `parentTasks` in the new position.
- The function's doc comment (`raddlefile.go:286-297`) and the `FabricReplay.Apply` doc comment (`replay.go:468`) both state the parent-held-park rule. They agree with each other and with the code.
- No other doc or comment describes the old behaviour, and no other caller or test uses the old signature.

I did not re-check the `doc.go` wording the review said matches the code. The F1 change needed no `doc.go` edit, and the earlier grep found no stale phrase about commit-side parks.

Tool calls:
1. `grep` over the repo for the function name and the commit-park phrasings, to confirm every caller and doc mention. My context held only the edited files, not the repo-wide set.

I created no throwaway repositories.
