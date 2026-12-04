```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens on the F8 change set (the sets the fix had to cover).

Findings left unchecked: none. F8 is the only finding with a set premise, and F9 is a `decision` finding the fixer does not own.

no findings

What was covered:
- **Files over their length entry:** the red-check run of `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, with one line added to `finalize.go`, reported only `finalize.go` (1723 against 1722). No other production file broke the cap or its entry. After the restore, `finalize.go` is 1722 lines, matching the entry, and `finalize_pr.go` stays well under the 1000-line cap.
- **Callers of `needsGitHubOnDisk`:** the calls in `finalize.go`, `finalize_queue.go` and `finalize_batch.go` are all in `package landingshed`, so the move breaks none. The earlier gate run on `./cmd/lym ./internal/landingshed` passed with 0 failures.
- **Mentions of the old line counts:** my search found no remaining 1756 or 1771 that refers to this file; the hits under `docs/research` are unrelated token figures. `_lym/landing/summary.md` names the move, and its "from 1819 to 1722" matches the merge-base entry of 1819 and the new entry.

Tool calls:
1. `grep` for `1756`, `1771`, `needsGitHubOnDisk` and mentions of `finalize.go` near GitHub or pull request across `.go` and `.md` files and the summary: my context had only searches run before the edit.
2. `git show` of `cmd/lym/filelength_test.go` at the merge base, plus `git diff --stat` for the three changed files: my context did not show the base entry behind the summary's 1819.
