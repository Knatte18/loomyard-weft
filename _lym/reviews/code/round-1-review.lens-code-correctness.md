```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Function / branch — case run — verdict**

- `commitOwnRecordsOnHost` (tentrecords.go):
  - No tent mark → `("", false, nil)`. Correct.
  - Tent mark set with `LYM_WORKTREE` empty → not routed. Correct, as documented.
  - A worktree that `lymcwd.ResolveWorktree` cannot resolve → returns `routed=false` with a non-nil error. **Wrong.** Every caller drops that error (finding 1).
  - `weftPath` belongs to another pair → not routed. Correct.
  - Own pair with no committer installed → `routed=true` and an error naming the way forward. Correct.
  - Own pair with the committer installed → `(sha, true, err)`. Correct.
- `InstallTentRecordsCommitter`: install, then restore to a nil previous value → `Load()` gives nil. Correct.
- `commitRecordsPathsHeld`, routed:
  - The host lands a commit → committed is true and the commit is recorded. Correct.
  - The host lands nothing (empty sha) → committed is false. Correct.
  - The committer fails → the error is returned. Correct.
  - Not routed → in-process `StageAndCommit`. Correct.
  - Routed is false but the error is set → the error is overwritten. Wrong (finding 1).
- `CommitEmptyWithTrailers`:
  - Routed with an unchanged `relPath` and AllowEmpty → the host makes an empty commit over the tip tree. Correct.
  - A `relPath` that matches no file → host stage error, returned. Correct, same contract as before.
  - Resolve error → swallowed. Wrong (finding 1).
- `commitWeftLocked`:
  - No positive entries, routed → empty commit with no pathspecs. The host stages nothing and commits the tip tree. Correct.
  - Routed with paths unchanged → sha is empty, so committed is false and the code takes `nothingStaged`. Correct.
  - Routed stage of an unmatched entry → the host's stderr text travels through the creel error, so the `did not match any files` branch still fires. Correct.
  - Resolve error → swallowed. Wrong (finding 1).
- `checkGitRequest`, records-commit shape:
  - Empty message → refused.
  - No pathspec and no AllowEmpty → refused.
  - Mode, Target, All or Update set → refused.
  - Pathspec `../x` or `:(top)x` → refused by the pathspec loop.
  - All correct.
- `decideGit`, records commit:
  - OwnRefusal set → refused first.
  - Embedded paths → refused.
  - HEAD detached → RuleGitHead.
  - Admitted → Action.
  - All correct. The embedded refusal's wording is wrong for this caller (finding 2).
- `Handler.gitFacts`: op `records-commit` → opens the records worktree and reads the records facts. Any other op → as before. Correct.
- `runGit`: the `Commit` field is carried into the answer. Correct.
- `ReadHostGitFacts` after its split into `readOwnBranch` and `readWorktreeFacts`, run for prime, own-branch refusal, stage, commit, soft reset and hard reset: order, returned facts and errors are all unchanged from before. Correct.
- `ReadHostRecordsFacts`:
  - Records branch missing → OwnRefusal. Correct.
  - Empty pathspecs with AllowEmpty → no embedded read, so the whole worktree is not scanned. Correct.
  - HEAD read from the records git dir. Correct.
- `runHostRecordsCommit`:
  - A link among the records git files → refused before any write.
  - Pathspec of a deleted tracked file → `add -A` removes it from both the real index and the private index.
  - Tree equals the tip tree without AllowEmpty → `""`.
  - With AllowEmpty → commit over the tip.
  - Branch moved after the facts were read → `ErrRefMoved` with the branch unmoved, and the real index keeps the staged paths, as an in-process `StageAndCommit` failure would.
  - Logic correct. The way-forward text is wrong (finding 2).
- `treeOverTip`:
  - Empty pathspecs → tip tree.
  - The private index is created by read-tree in the stage directory, which the stage-dir grant covers, and its name differs from the stage copy's `index`.
  - Gitlink in the private index → refused.
  - Correct.
- `RunHostGitOperation`: the records-commit branch fills `Commit`; a failure answers exit 1. Correct.
- `openHostGitAt` / `OpenHostRecordsGit`: the records worktree is a linked worktree, so it is not refused as prime. Correct.
- `CommitRecordsOnHost` (creelcli):
  - Broker refusal → error returned unchanged.
  - Exit code non-zero → error carrying the host's stderr.
  - Exit 0 → `answer.Commit`.
  - Correct.

**Findings**

1. **MEDIUM**, class `design`, `internal/fabricengine/tentrecords.go:49-51`. When `lymcwd.ResolveWorktree` fails, `commitOwnRecordsOnHost` returns `routed=false` together with an error. That breaks its own contract ("routed is false, with nothing done"). Each caller declares `sha, routed, err := …` and, on `!routed`, reassigns `err` from the in-process commit, so the resolve error is dropped silently. A tented session's own records commit then falls back to an in-process write on the tent's grants instead of failing or routing.
   - Evidence: `commitweftpaths.go:50-54`, `recordsgit.go:166-170`, `recordsgit.go:190-193` and `recordsgit.go:206-209`.
   - Fix: return `routed=true` with the error, so the caller returns it.
2. **LOW**, class `design`, `internal/fabricengine/hostgitrequest.go` (`RunHostGitOperation`, the `ErrRefMoved` wrap) and `internal/strandbroker/decidegit.go` (`refuseEmbedded`). Some refusal texts are wrong for a records commit, which a lym verb sends rather than a git command:
   - A moved records branch answers "way forward: run the git command again".
   - An embedded path answers "the stage reaches … stage the other paths by name", but the agent chose neither the git command nor the pathspecs.
   - Neither text tells the caller what to do.
   - Evidence: `hostgitrequest.go`, the `errors.Is(err, gitrepo.ErrRefMoved)` branch; `decidegit.go` `refuseEmbedded`.

I created no throwaway repositories.

Tool calls:
- One grep for glob characters in the pathspecs that callers of `CommitRecordsPaths`, `CommitAnchoredPaths`, `CommitAnchoredPathsWithTrailers` and `CommitEmptyWithTrailers` pass. The host stages pathspecs literally and the old in-process path did not, and my context lacked those callers' arguments. It found none, so there is no finding.
