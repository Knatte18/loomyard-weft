```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal and the parent's added decision (B).

**Per change: what it traces to**

| Change | Traces to |
|---|---|
| C1. New `renderTargetList` and `targetListWholeLimit` (`internal/gatecli/targetlist.go`) | Decision (B), "one shared renderer in gatecli" |
| C2. `narrowedSteps` no-test line (`tierrun.go:367`) | (B), narrowedSteps |
| C3. Farm no-test line (`farmattempt.go:251`) | (B), farmattempt |
| C4. `tierSite` slot label (`run.go:886`) | (B), the tierSite slot label |
| C5. Edited-test-files line (`cardtiers.go:148`) | (B), the test-files line |
| C6. Budget re-run stderr line summarized, log line kept whole, and the failed re-run cause line (`budget.go:264-266, 292`) | (B), the budget line, plus "No change to logs" |
| C7. No-targets refusal (`tiers.go:204`) | (B), the no-targets refusal |
| C8. The rewording "the targets X" → "its targets, X," in that refusal, and the exact string in `tiers_test.go:584` | Forced by C7: a summary such as "the targets 9 targets (...)" would not read. No other test or doc quotes the old wording. |
| C9. Marked-scope refusal (`only.go:117`) and the unmatched clause of `narrowedLine` (`only.go:161`) | (B), "every gate stderr line that joins every target". The parenthetical list does not name them, but the "every" rule covers them. |
| C10. New `doc.go` paragraph (`doc.go:148-151`) | Forced doc for C1–C9 |
| C11. `targetlist_test.go` | Forced test for C1 |
| C12. Allowlist entries for `docs/research/platform/account-dir-trials/` in `internal/fslink/linkcalls_enforcement_test.go:28` and `internal/lymcwd/enforcement_test.go:122` (commit 677b97b22) | **None** |

**Per decision: what builds it**

- Goal (cut what an agent reads for a long gate target list): C1–C9.
- Added entry (B), the renderer used at its six named sites: C1–C7, with C9 under its "every" clause.
- (B), "No change to logs or run records": C6 keeps the run log whole. Finding 2 is the gap.
- (B), "Leave (A) out": honored. No plan-card change is in the diff.

Other remaining joins, checked and not findings:
- **`noTestNotice` (`tierrun.go:883`):** for vstest, `inv.targets` holds one project path (`scope.go:45`), so it is not a long list.
- **`only.go:134` and `narrowedLine`'s `names`:** these join test names, not targets.
- **`tierrun.go:599`:** joins only the packages running at a memory kill.
- **`green.go:644`:** a logger line. Its sibling at `green.go:646` is a `go list` failure error, also out of scope.

**Findings**

1. **Severity MEDIUM, class `scope`.** Location: `internal/fslink/linkcalls_enforcement_test.go:28` and `internal/lymcwd/enforcement_test.go:122`.
   - **Summary:** commit 677b97b22 adds allowlist entries for the account-dir trials. Neither the board goal nor decision (B) asks for that, and no `Pattern-Departure:` trailer explains it.
   - **Evidence:** the merge base 07a2b723b added `docs/research/platform/account-dir-trials/{session,grants}/main.go`, which call `os.Symlink` and `os.Chdir`. Main's history of both enforcement tests carries no such fix.
   - **Likely reason:** the edit makes the base's own guard tests pass. It is not forced by any change that traces to a decision.
   - **Fix:** leave the code in place and defer to the run's parent. The parent either accepts it as the change the verify gate needs or files it as a board note.
2. **Severity LOW, class `scope`.** Location: `internal/gatecli/run.go:886`.
   - **Summary:** the summarized `tierSite` label also lands in lym's logger. The slot-wait log lines `gateslot/pool.go:188,194,233,252,259` log `h.Site`, so they now carry the summary instead of every target. Decision (B) says "No change to logs".
   - **Evidence:** the label is the same string the Holder record stores (`gateslot/pool.go:80`).
   - **Fix:** accept it as a consequence of the label (B) names, and qualify `doc.go:151`'s claim. The alternative is to keep the targets whole in what the pool logs.

Tool calls:
1. `grep` for the callers of `noTestNotice` and the definition of `tierTestTargets`: needed to judge whether the `noTestNotice` project join is a long target list, which the manifest did not show.

No throwaway repositories created.
