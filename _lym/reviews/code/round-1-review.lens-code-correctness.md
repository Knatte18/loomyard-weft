```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff at `4d360175..HEAD`.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `gitrepo.AddedPaths` | empty tip; root commit; add then delete; merge that adds a file only in its resolution; file from an unpushed parent; type change; `log --stdin` with `--not --glob` | correct |
| `parseAddedPaths` | empty output; commit with no path (empty field, never indexes an empty slice); normal framing `\0\n`; merge framing `\0\0` | correct |
| `unpublishedSecretCommits` | nothing added (config never read); failed git read; unresolvable worktree; malformed pattern | correct: every failure refuses |
| `refuseSecretFiles` | no hits; hits on a branch tip | correct |
| `refuseSecretFiles` | tip is the owner archive's off-branch commit | wrong way forward, finding 2 |
| `holdsPublishableCommit` | commit absent; read failure; secret present | correct in itself; its hand-over caller is finding 1 |
| `readUnpushed` | `CurrentSHA` fails (`SecretsErr` is kept, push refused); ceiling set; `HasUnpushed` false; `HasUnpushed` error (check still runs) | correct |
| `SendLimit`, `stepPush` | ceiling; checked tip; empty branch (`PushRebaseFree` then fails on `CurrentBranch`) | correct |
| `SendLimit` on a retry | branch rewritten between check and send | wrong, finding 4 |
| `judgeSecrets` | `SecretsErr`; no commits; two commits | correct |
| `classifyFailure`, `record` | class `secret_file`, landings set | correct |
| `FailedPushWayForward` | `secret_file` on a pair and on the prime | correct |
| `repushOverOriginContained`, `resetUnnamedTip` | named tip holds a secret: returns false, so the push is refused as origin ahead | correct |
| `PushRescue` | code tip with a secret; records side | correct |
| `archiveOwnerTip` | clean tip; secret in a commit; untracked `.env` | findings 1 and 2 |
| `readOwedTip` | owed tip holds a secret | finding 1 |
| `pauseOnSecretFile` | nil error; other error; new pause | correct |
| `pauseOnSecretFile` | already covered; failed pause under a rescue | findings 3 and 5 |
| `pushPastStop` | rescue refused, records side still rescued | correct apart from finding 5 |
| `pusherDeps.pushTarget` | nil; owed; refused; capped parent tip | correct |
| Weaver removals (`checkRecordable`, `checkStoppedBatch`, `nextAttemptRung`, `failedStopCause`) | done, needs-parent, failed stop | correct |

**Findings**

1. **MEDIUM, design.** `internal/fabricengine/handover.go:250` with `internal/fabricengine/ownerarchive.go:133`.
   - Summary: a code tip that holds a secret file stops the whole hand-over instead of being left out of it.
   - Trace: `holdsPublishableCommit` answers false, so `handOverOwedTip` skips the push. `HandOverRule` then lists the owner archive of the code side, then the records side. `archiveOwnerTip` returns `ErrSecretFile` for the code tip, `lastFailed` ends the flow, and neither the records archive, the notice nor the hand-over mark is made.
   - `pairteardown.HandOver` returns that error after it has ended the run's processes, and every later attempt fails the same way until someone rewrites the branch.
   - The change description says "A hand-over leaves out a code tip that would publish a secret file".
   - Evidence: `internal/fabriccore/handover.go:115-133` (`HandOverRule`), `internal/fabricengine/ownerarchive.go:133-137`, `HandOver` in `internal/pairteardown/handover.go`.

2. **MEDIUM, design.** `internal/fabricengine/ownerarchive.go:134`.
   - Summary: an uncommitted secret file blocks the archive with a way forward that cannot work.
   - Trace: with `CommitUncommitted` set, as every hand-over sets it, and an untracked, unignored `.env`, `commitUncommittedOffTip` builds a commit off the tip through `git add -A`. `refuseSecretFiles` then names that commit and says to "rewrite the commits origin lacks".
   - No branch holds that commit, so there is nothing to rewrite. The working step is to move, delete or ignore the file. Each retry builds another such commit.
   - Evidence: `ownerarchive.go:112-116` and `133-137`; `WorktreeTree` at `internal/gitrepo/treereads.go:649-672`; `SecretFileWayForward` at `internal/fabriccore/secretpush.go:35`.

3. **MEDIUM, design.** `internal/loomcli/prepush.go:312` (`pauseOnSecretFile`).
   - Summary: a push refused while another pause covers the run never pauses the run itself.
   - Trace: the pusher pushes under a hub or run pause. The refusal is recorded, then `c.pause` sees `pauseCovered` and returns `(false, nil)`, so no pause entry is added. The refusal record now makes `TargetRefused` true, so no pusher attempts the push again.
   - When the unrelated pause lifts, the run goes on unpaused. The refusal's own mail still goes out, but the entry asks that the refusal stop the run. A `lym tender resume` without the repair ends in the same state.
   - Evidence: the `pause` seam in `prePushCheckOf`; `internal/runpusher/run.go:182-187`; `internal/runpusher/start.go:212`; `pattern/PATTERN-pair-remote.md`: "A pause of the hub or of the run holds no push but the board's."

4. **LOW, design.** `internal/fabriccore/pushside.go:338` and `internal/fabricengine/pushclassified.go:363`.
   - Summary: a retry sends the first checked commit even after the branch was rewritten.
   - Trace: `CheckedTip` is read once. If the branch is amended or rebased during the backoff (1, 2 and 4 s) or a wait on the host, the retry pushes the abandoned commit. Origin then holds a commit the branch lacks, so the next push is refused as not fast-forward.
   - The base pushed `refs/heads/<branch>`, which git resolves when it sends. `repushOverOriginContained` compares HEAD with origin, not `CheckedTip` with HEAD, so it does not catch this.
   - Fix: when `CheckedTip` is no longer contained in HEAD, read and check again before sending.
   - Evidence: `pushclassified.go:340-364`; `internal/gitrepo/push.go:89-107`; `internal/gitrepo/pushretry.go:33-42`.

5. **LOW, design.** `internal/loomcli/prepush.go:354-356`.
   - Summary: a refused rescue whose pause also fails posts a notice on every pusher attempt.
   - Trace: the refused rescue returns `ErrRescueOwed`, so the pusher retries. Each retry calls `pauseOnSecretFile`, which posts whenever `pauseErr != nil`. The `quiet` flag skips `rescueFailureNoticed`, the once-per-divergence guard other rescue failures pass.
   - Evidence: `prepush.go:312-322` and `351-360`.

Outside my lens: `runOwnerTag` for the parent's tip, and the code-side archive tags that `DiscardOriginRule` and `OwedTagPushes` push, reach origin with no secret check.

**Tool calls**
1. `pushretry.go`, `recordPushIfAdvanced`, `ReadCoverage`, `WorktreeTree` and a grep of the pusher's refusal conditions. My context lacked the backoff lengths, what the archive's temporary commit includes, and what stops a pusher.
2. `internal/runpusher/run.go:290-420` and the callers of `TargetRefused`. My context lacked what the pusher does after a refused attempt.

I created no throwaway repository.
