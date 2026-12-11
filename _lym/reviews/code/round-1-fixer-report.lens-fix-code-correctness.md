```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness lens) of the F1 change to `closeRecordedPullRequest` and its test rows.

**One finding**

**MEDIUM: the new tented path for a merged or closed pull request runs a synchronous git push inside the tent**

- **Changed text:** `internal/landingshed/prreview.go`, `closeRecordedPullRequest`. When the status is not `StateOpen`, it now falls through to `stopLiveSession` and `removePRRecord` inside a tent.
- **Summary:** `removePRRecord` calls `commitPRRecord`, whose production seam commits and then pushes synchronously. The tent refuses that push, so the row may end in an error instead of the `Done` the new test row claims.
- **Evidence:**
  - `internal/loomcli/landingdeps.go:633-668` (`pullRequestRecordCommitter`) calls `pairteardown.PushRun`, which runs `fabricengine.PushPairAnchored`. Only `errPushStopped` and `IsPushOwed` errors are swallowed; any other push error is returned.
  - That path has no tent check. The only one I found in `fabricengine` is in `spawn.go`, for the detached pusher.
  - `docs/tenter-network.md` says the routes allow no `git-receive-pack`, and "A push from inside the tent is refused".
  - `PushPairAnchored` pushes the pair, so it may also try to push unpushed task-branch commits (`CodeCeiling` only bounds how far).
  - The test row `ATentedNoWithAMergedPullRequestRemovesTheRecordWithNoHalt` cannot see this, because the fixture's `CommitRecord` is a fake.
- **Not verified:** I hit the call cap before reading `fabriccore.IsOwedClass`, so I don't know whether a tent-refused push counts as owed. If it does, the seam logs a warning, returns nil, and this finding drops. If it doesn't, the record is already removed and committed locally when the row errors, so a later re-entry finds no record and returns `Done`.
- **To settle it:** read `internal/fabriccore/pushowed.go` (`IsOwedClass`) and the class a proxy-refused `git push` gets.

**The rest holds**

- Failures of `pr.API`, `Status` and `Close` produce the same action strings and `githubFailure` handling as before.
- An open pull request in a tent still halts with `HaltTented` and keeps the record.
- `decide` is the only caller I saw.
- Both changed test rows failed against the old order, as the red run's output shows.

No throwaway repositories created.

**Tool calls**

1. Grep for the `CommitRecord` wiring: my context held only the seam's one-line doc.
2. Read `pullRequestRecordCommitter`: its body was not in context.
3. Grep for tent checks in the push packages, plus the end of that function: neither was in context.
4. Grep for `tenting.Inside` and `PushRun`: the push path was not in context.
5. Grep for `IsPushOwed` and tent mentions: the owed classification was not in context.
6. Grep for the owed classes, plus `docs/tenter-network.md` lines 125-150: context started at line 136, and the class helper had not been read.
