```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out, building concrete cases where they are wrong or break something.

1. **MEDIUM** — card 12, "Confined git" and the "syncs the records through a fabric opened with `UseHostRecords`" bullet (F2): the records sync after the reset still runs unconfined git on the code worktree's index.
   - `fabricSync` → `CommitWithTrailers` → `Fabric.commit` runs `readForeignProbes` when there is no merge record.
   - That calls `f.code.MergeHeadPresent` and `f.code.ConflictedFiles` (`commit.go:88-100`, `mergestate.go:145-153`).
   - `UseHostRecords` does not replace `f.code` with the confined handle; only card 8's `host` field does.
   - Card 8's `readForeignProbes` change is keyed on host mode, and at most swaps the `MERGE_HEAD` read.
   - F2's premise and D7 cover every host git child that reads the index, and the finding named the steps after the reset. The card confines only "every git child of the plan".
   - Possible fix: the reset's sync fabric also takes the `HostGit`'s confined handle as `f.code`.

2. **LOW** — card 12, "The records push": "leave the code side out, as it does in the prime" (F3) has one effect the prime never has.
   - `coalesceFlagged` takes and re-reads flags of owed sides only (`pendingflags.go:155-177`).
   - A concurrent pair pusher that finds the lock busy flags the code side and exits. A `RecordsOnly` holder never pushes it, so the flag and its commits wait for the next pair push.
   - Nothing is lost, but the card does not state this.

No other concrete breakage in the proposals carried out for F1, F4, F6–F9, F11–F13 and F15–F17. The no-follow transcript reads do not trip on this machine's account layout, where each `projects` directory is a real directory.

Tool calls (throwaway repositories created: none):
- `ls -ld` of the Claude config and `projects` directories, plus a grep for links in `claudeengine`: the context did not show whether transcript paths pass through symlinks.
- Read of `coalesceFlagged` in `pendingflags.go`: the context showed only its call site.
