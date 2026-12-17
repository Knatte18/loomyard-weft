```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches, with the case run**

1. `OpenHostGit` and `OpenHostRecordsGit`, which pass `checkStart` = true (hostgit.go:103, hostrecords.go:22).
   - Case: the policy is installed but not approved.
   - `ForHostGit` passes, then `checkHostGitStart` hits `ErrRefused` and returns `HostGitRefusal`, joined with `Close`.
   - **Correct:** same as before.
2. `openHostGitAt` with `checkStart` = false (hostgit.go:137-143).
   - Case: the policy is missing. `ForHostGit` sees no grants file and returns `HostGitRefusal` at open (tenting/hostgit.go:84-87), so a missing policy is still refused at open. **Correct.**
   - Case: the policy is unapproved. No tenter starts. `confined` is set from `confinement.Wrap`, the same as on the checked path. **Correct.**
3. `checkHostGitStart` (hostgit.go:148-157).
   - `ErrRefused` returns the wrapped refusal; `ErrCheckTimedOut` returns the timed-out way forward.
   - Any other error is returned raw, and nil returns nil. The caller joins `Close` on every non-nil result.
   - **Correct:** equivalent to the code it replaced.
4. `OpenHostGitFor` (hostgitrequest.go:144-146).
   - stage → false, commit → false, reset → true. An unknown kind gives true, which is the safe default.
   - Records and board kinds never reach it: handler.go:163 and 174 route them elsewhere.
   - **Correct.**
5. `HostGit.Commit` and `commitTree` (hostgit.go:218-237).
   - Case: write-tree is refused with exit 125. `asRefusal` wraps it, as before.
   - Case: `WriteCommitTree` fails. The error is returned and the ref is not moved.
   - Case: `moveOwnRef` hits a moved ref. It returns `ErrRefMoved` and the branch stays where it was.
   - The hostmerge caller (hostmerge.go:468) behaves as before. **Correct.**
6. `runHostCommit` reusing the tree (hostgitrequest.go:494-515).
   - Case: the tree equals the tip's tree and `AllowEmpty` is false. It refuses with "nothing to commit" and nothing is written.
   - Case: `AllowEmpty` is true. The same tree is committed.
   - Case: the tented session rewrites the index between the old two write-trees. Before, the committed tree could differ from the one judged empty or non-empty. Now the judged tree is the committed tree.
   - **Correct, and an improvement.**
7. The `open` closure in `strandbroker gitFacts` (handler.go:170-176).
   - `op.Kind` is captured by value before the records override, and a records kind replaces both `open` and `read`.
   - On a read error, `Close` is joined. **Correct.**
8. Commit under an unapproved policy, end to end.
   - Before the first confined run, only these run: `readOwnBranch` (an unconfined `RefSHA` and a config load), `readHeadFacts` (store `RefSHA`), `ReadUnfinishedOperations` (stats) and `Decide`. None of them writes. These same unconfined reads ran before the change too, just after the check.
   - The first confined run is write-tree in `RunHostGitOperation`. Tenter refuses with exit 125, and `asRefusal` yields `HostGitRefusal` in an exit-1 answer.
   - Nothing changes, and the refusal text and way forward are kept.
   - **Correct, with one differing delivery: finding 1.**
9. Stage under an unapproved policy, end to end.
   - `ReadHostGitFacts` calls `embeddedUnder`. `walkStart` and `ReadDir` are host Go reads only.
   - `IgnoredPaths` exits 125, not 1, so it is not taken as "none ignored" (treereads.go:474). `asRefusal` turns it into the policy refusal (hostgitrequest.go:249).
   - Boundary: a worktree with no subdirectories, so `children` is empty and `IgnoredPaths` runs no git (treereads.go:460). `IndexGitlinks` still runs confined and refuses (hostgitrequest.go:251-253).
   - Boundary: the pathspec hits a nested repository at `walkStart`. `IndexGitlinks` still runs.
   - The refusal comes back through the same broker-error channel as before. **Correct.**
10. The time limit on the stage and commit paths.
    - `runCheck` was bounded by its time limit (tenting.go:910). A local confined git run has no deadline: gitexec bounds only remote commands (gitexec.go:43-45).
    - The old flow ran unbounded confined runs right after the check anyway, so no new hang is introduced.
    - What is lost is only the timed-out refusal with its "run again once the machine is less busy" way forward, for stage and commit. The change description names this.
    - **Correct**, at most an accepted difference.

**Findings**

1. LOW, design. A commit refused by policy now arrives in a different form, and the broker's log loses the reason.
   - Location: internal/strandbroker/handler.go:170-172 together with internal/fabricengine/hostgitrequest.go:475-476.
   - Before: the refusal was a broker error. The shim printed it with the `git: ` prefix and exit `exitFailed` = 1 (gitshim/run.go:288-289, 89-91), and `logGitServed` recorded the refusal text as its outcome (handler.go:228-235).
   - Now: it is an `Answer` with `ExitCode` 1. The stderr shows without the prefix, and the served log records only outcome `1` (handler.go:210, 236).
   - Precedence also changes: for a commit, an admission refusal from `Decide` (for example, HEAD not on the own branch, or a merge in progress) now reaches the caller before the policy refusal, which used to come first at open.
   - The exit status and the way forward are kept.
   - Evidence: handler.go:63, 97-99, 117, 210, 228-236; hostgitrequest.go:475-476; gitshim/run.go:287-297.

No other finding: every other function and branch above runs correctly on its cases.

I created no throwaway repositories.

Tool calls:
- `grep` of `internal/gitexec` for timeouts and deadlines: my context did not show whether a local confined git run is bounded in time, which point 10 depends on.
