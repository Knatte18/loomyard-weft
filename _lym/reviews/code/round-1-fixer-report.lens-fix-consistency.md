```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1 change (commit `27b1f3f04`, `internal/testkit/tmuxrec/save_test.go`).

**Findings**

- **MEDIUM**: `_lym/landing/summary.md`, "What changes", last bullet. The change description still says the test pins the full error text. The bullet reads: "`TestSave_FailedWriteNamesTheHostItRanOn` (tier 0) saves into a missing directory and pins the full error text." Since the fix, `save_test.go` checks only the prefix through `open <path>: `, plus `errors.Is(err, fs.ErrNotExist)`. The commit's own `Loosened-Check` trailer says the same, so the description contradicts both. The bullet's next sentence, "It fails on the old `Save`", still holds, since the old text lacks the host prefix.

I found no other disagreement. The grep over `internal/testkit`, `docs` and `pattern` showed no other copy of the old exact-string assertion in `tmuxrec`. The `Save` doc comment and its two error formats in `tmuxrec.go` still agree with the new prefix assertion.

Tool calls (1), and I created no throwaway repository:
- One Bash call read `_lym/landing/summary.md`, grepped for the error wording and ran `git log`. My context lacked the change description, other copies of the wording and the full commit messages.
