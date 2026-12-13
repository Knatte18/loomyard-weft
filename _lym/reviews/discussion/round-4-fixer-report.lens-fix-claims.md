```yaml
lens: fix-claims
outcome: reported
```

Task: check every claim the round-4 fix added or rewrote against the code at this worktree's HEAD.

No findings.

Claims checked, and what holds each one:
- **Merge-in concludes in the same run.** `awaitsConclude` covers `MergeOutcomeStaged` (`internal/fabriccore/merge.go:227`), and `gitrepo.MergeStart` runs `--ff --no-commit` (`internal/gitrepo/merge.go:56-61`). So a clean non-fast-forward `merge-in` reaches `concludeAnswer` in the same run, as D10 now says. `merge-in` has no squash or no-ff option, so the fast-forward and merge-tree forms cover every case.
- **Merge refusals.** `merge-in`'s dirty, in-progress and foreign refusals come from `mergeRefusal`. `merge-stage` is `MergeStageResolved` (`internal/fabriccli/merge_verbs.go:251,281`), whose not-conflicted refusal is `placeStagedPaths`. Continue's conflict-stands and `JudgeRecordedMergeGone` refusals are in `continueReasons`. The undo of a failed start resets to `facts.CodeStart`. All match the new D10 text.
- **Facts read from HEAD.** `readStarts`, `readUpToDate` and `readHeads` read HEAD through `reader.headCommit` (`internal/fabricengine/merge.go:271-348`).
- **The prime's `git_dir`.** `tenting` fills `git_dir` from `geometry.GitDir`, which is the common dir for a main worktree (`internal/tenting/tenting.go:474`).
- **Read-only entries in tenter.** Under the namespaces layer, `missing: refuse` refuses a missing path. Without that layer nothing is mounted. `type: file` is a valid key. Source: the tenter README at the pinned version, lines 676-692.
- **Remote-only commits.** `RemoteOnlyCommits` reads the branch and HEAD (`internal/fabricengine/remoteonly.go:24-31`). `moveRemoteTaskBranch` refuses and lists the commits (`destroy.go:2909-2910`).
- **`lym-host` is probed.** The user state directory is in `tentGuards`' paths (`internal/shuttleengine/tenterreach.go:82`).
- **`shuttle.tenting`.** The key exists under the `shuttle` module (`internal/shuttleengine/config.go:91,143`).
- **PATTERN change bullets.** Both rule texts measured 277 and 276 characters before the fixer's final wording, under the 280 cap (`internal/pattern/check.go:25`).

I created no throwaway repository.

Calls made:
1. Read `tenterreach.go:100-140`, `awaitsConclude` and grepped the fabriccli stage verbs, to confirm the guarded paths and the clean-conclude path, which my context did not show.
2. Read `mergeOutcomeString` and `gitrepo.MergeStart`, to confirm a clean merge-in ends as staged.
3. Grepped the `merge_verbs.go` merge flags, the `mergeparent.go` merge-in line and the shuttle config key, to check the options merge-in takes and the `shuttle.tenting` name.
