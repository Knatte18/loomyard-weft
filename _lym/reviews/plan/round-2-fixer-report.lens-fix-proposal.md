```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F15, F16, F17, F18) by building cases where each one fails.

Unchecked list: none. I challenged all four proposals.

**F15 (card 1, `internal/shedengine#TestMain` gains `gitkit.HermeticGitEnv()`):** no case found that breaks it. `cmd/lym/hermeticenv_test.go`'s `allowedNonHermetic` does not list `internal/shedengine`, so the new call leaves no allowlist entry stale. Calling it before `tmuxkit.Main` matches `internal/fabricengine/testmain_test.go:23-24`.

**F17 (card 6, own-merge rule and rows):** no case found that breaks it.
- A tip behind its upstream gives an empty `CommitsNotIn` (`handover.go:440-442`), and the rule's "no commit beyond the upstream" arm covers that.
- A run's own merge leaves the merge commit as the one "other" tip with two parents, which is the holding arm.
- The parent step is gated on a named pair (`handover.go:90,101`), as the rewritten line says.

**F18 (card 6, first `TestHandOverTips` row gains a parent):** no case found that breaks it.
- `ownCommits` comes from the pair's HEAD. HEAD stays at `localCode`, since the archive's commit of `uncommitted.txt` is made off the tip and the row already asserts this at `handover_integration_test.go:91`. So only the merge commit is foreign, and the parent is tagged and reset.
- The prime's branch is not `d.warpBranch`, so `requireNothingPushed` still holds.
- The three tags are the pair's code and records tags plus the parent's tag (`archiveParentMerge`, `handover.go:489-494`). Each push passes through the archive tag hook, so a count of three is consistent.

**F16 (card 5, line 99 onward): one finding, LOW.**
- Changed text: "After the replay the rule rereads the base and the status file as `commitEntry` does today … the namespace is not read again."
- Summary: the reread names no field or phase. The card's one read of base and status file is `FieldTakeoverBranch` in `PhaseUnderLock`, and that read includes the namespace (card 5 line 82). So the sentence describes a partial reread of that field without saying which phase or field asks for it.
- Evidence: D3 requires that every mid-flow reread is a boundary or a phase. The review's own issue text says the same ("D3 makes every mid-flow re-read a boundary or a phase"). The new sentence leaves the reread's phase or field open, and a reader would notice. The behaviour itself is right: `rewriteOverOrigin` returns `commitEntry`'s error alone (`takeoverwrite.go:287`), and the replay has already dropped the entry, so listing no drop is correct.

Tool calls made:
- Grepped `cmd/lym/hermeticenv_test.go` for a `shedengine` entry in `allowedNonHermetic`. My context held only the guard's opening lines, not its allowlist.
