```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the cards add, I checked whether its named next step can succeed from the state it leaves.

1. **MEDIUM** — Card 8 (`tenter-shim-grant`), D1 and code runs: inside a tent, a code run's way forward cannot succeed.
   - Card 8 has `forAgent` call `EnsureGitShimDir(tenterPath)` for every tented start, revival and code run. Card 9 gives code runs no shim directory, but the policy still declares `git_shim_dir` as `{kind: dir}`.
   - A code run resolved inside a tent from a lym binary at another path (D2's case: a lym the agent builds or runs with `go run`) has no shim directory yet. `EnsureGitShimDir` then tries to `mkdir` and write under the shim root, which the tent cannot write.
   - The run then fails with the way forward "make the per-user lym state directory writable". A tented session cannot take that step, and must not.
   - Evidence: card 8 Intent ("it runs for every tented start, revival and code run", "A failure is an error … way forward: make the per-user lym state directory writable"). `internal/shuttleengine/tenter.go` documents that `CodeRunConfinement` is "Resolved inside a tent" too. Card 9 says `codeRunPath` answers "no `ShimDir`".
   - Fix direction: a code run fills the placeholder without writing anything, for example the session's existing directory or the root itself. Alternatively, `EnsureGitShimDir` writes only from an unconfined start and checks for the directory inside a tent.

2. **MEDIUM** — Cards 3 and 4 (`embeddedRepositories` and `RuleGitEmbedded`), D6's "paths to take": the refusal fires on paths the add would never take.
   - The walk covers "the whole tree for `All`, `Update` or no pathspec", ignores the ignore rules, and lists every directory holding `.git`.
   - So `git commit -am` and `git add -u` refuse whenever an ignored or untracked nested repository exists in the worktree, though `-u` never takes an untracked one. Hardener sandbox hubs under the worktree's `.lym` are one such case (`internal/lymdirs` doc, `HardenSandboxDirName`).
   - The named way forward, "stage the other paths by name", only progresses by giving up `-a` and `-u`, the commonest forms in the transcripts (D4 Rationale).
   - Evidence: card 3 Intent, the "The facts" bullet on `Embedded`; D6 says "a stage whose paths to take include an embedded repository".
   - Fix direction: in update mode, take only tracked gitlinks from the index. For `-A`, skip paths git ignores, read through a typed `gitrepo` method.

3. **LOW** — Card 4, `RuleGitInProgress`: the merge way forward fails for most callers, and cherry-pick and revert get only the host shell.
   - A merge names `lym fabric merge --continue` or `--abort`. Inside a tent those verbs reach the broker only as `fabric-merge`, which `tent-git-host-runs` card 10 admits only for a merge task's writer. Any other strand gets a second refusal (`gated-caller`).
   - Cherry-pick and revert name only the operator's host shell.
   - Yet D7's in-place `git reset --hard` or `--mixed` to HEAD moves no ref, D6 admits it, and it removes `MERGE_HEAD`, `CHERRY_PICK_HEAD` and `REVERT_HEAD`. That is a step the caller can take in the tent, and the card does not name it.
   - Evidence: card 4 "The rules" bullet `RuleGitInProgress`; D7 bullet on mixed and hard resets removing merge state; the snapshot's card 10 `admitGatedCaller`.

4. **LOW** — Card 6, refusal wording: several refusals fall through to "the host shell for the rest", which is not the step that progresses.
   - Cases: a commit with no `-m` or `-F` (the step is to add `-m`); `-c` or a location variable on a forwarded subcommand (the step is to drop or unset it); `add -N`, `-p`, `-e`.
   - For `commit --amend`, the host-shell route sends the agent to the operator for a rewrite lym's own guard forbids. That guard names "make a new commit instead".
   - Evidence: card 6 "The table" closing sentence: "The ways forward: … the host shell for the rest (D4)".

5. **LOW** — Card 4, `RuleGitRequest` reused for a target that `TargetIsCommit` denies: its way forward does not progress.
   - The way forward is "run the command through the shim, which sends the request lym takes". But the shim already sent that target after resolving it with `rev-parse --verify <rev>^{commit}` (card 7), so re-running reaches the same refusal.
   - Evidence: card 4, "The rules" bullets `RuleGitRequest` and "RuleGitRequest again for a reset target that `TargetIsCommit` denies".

6. **LOW** — Card 7, commit hooks: a hook whose runner uses `git stash` stops every commit, with no way forward named for that case.
   - Hook runners that back up unstaged changes with `git stash` run in the code store under the shim. Card 6 refuses stash, with the way forward "a commit in place of a stash", which a hook cannot take.
   - So every commit stops at that hook, and only `--no-verify` gets past it. The card names neither that path nor this bound.
   - Evidence: card 6 refused list (`stash`, every form but `list` and `show`); card 7 `runCommitHooks` runs hooks with the shim on PATH.

Further tool calls: none.
