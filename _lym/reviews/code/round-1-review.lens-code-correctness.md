```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff, read-only.

## List: function or branch, case run, result

**`internal/gitrepo/revwalk.go`**
- `AddedPaths`, run on real git over these commits: root commit, side-branch file, a file added only in the merge, a file from one parent, type change, rename, empty commit. All correct: the merge lists only the file it adds itself, and the type change lists nothing.
- `AddedPaths` with no matching `refs/remotes/origin/*`: walks the whole history, as documented. An invalid tip gives an error. Correct.
- `parseAddedPaths` with empty output, a commit with no paths, several paths, and a path starting with a newline: correct. No repository path starts with `/`, so the framing is unambiguous.

**`internal/fabricengine/secretfiles.go`**
- `unpublishedSecretCommits` with nothing added, a failed git call, an unresolvable worktree, a malformed config: correct, it fails closed.
- `refuseSecretFiles` with hits, none, an error: correct. For a synthetic archive commit the way forward is wrong (F3).
- `holdsPublishableCommit` with a missing commit, hits, an error: correct.
- `readUnpushed`:
  - Failed `CurrentSHA`: refused, correct.
  - `HasUnpushed` error: still checked, correct.
  - `HasUnpushed` false: skips the check but still sends `CheckedTip` (F5).

**`internal/fabriccore`**
- `judgeSecrets` with an error, hits, none: correct.
- `SendLimit` with a ceiling, with a tip only, with neither: returns the right value. Its use in retries is wrong (F2).
- `stepPush`:
  - Empty branch, code side: sends unchecked (F5).
  - Transport retry: same SHA, so nothing unchecked goes out.
- `SecretFileError`, `describeSecretHits`, `FailedPushWayForward`: correct.
- `classifyFailure` with outcome -1 and class `secret_file`: the cause is `verdict.Err`, and `errors.Is` holds. Correct.

**Other push paths**
- `PushRescue`, code and records side: correct.
- `archiveOwnerTip`, code side: the check is right for committed work. With `commitUncommitted` see F3.
- `readOwedTip` with a secret tip: `Held` is false, so the flow goes on to the archive, which refuses. Correct.
- Hand-over's parent tag: unchecked (F4).
- `repushOverOriginContained`: F2.
- `resetUnnamedTip` with a secret tip: returns false, so nothing is sent. Correct.
- `landed` with a commit made during the push: F6.

**`internal/loomcli`**
- `pauseOnSecretFile` with nil, another error, a first pause, already paused, a failed pause: correct.
- `pushPastStop` with a refused code rescue and a records rescue that opened: contradictory notices (F7).
- `pusherDeps` with a pair, the prime, a capped tip: correct.

**`internal/weaverengine`**
- `endAttempt`, `checkRecordable`, `checkStoppedBatch`, `nextAttemptRung`, `failedStopCause` without the secret branch: correct.

## Findings

**F1. BLOCKING, design. `internal/fabriccore/taskbranchdiscard.go:103-107`, run by `internal/fabricengine/runners.go:606-612`**
- **Summary:** cancelling a run pushes its unpushed code tip to origin as an archive tag, with no secret check.
- **Case:** the pusher refuses a code tip that adds `.env` and pauses the run, then the operator cancels it.
  - `DiscardOriginRule` has `LocalTip` set and `OriginTip` empty or behind it, so it emits `ActionTagPush{Store: StoreCode, SHA: LocalTip}`.
  - `runTagPush` calls `pushArchiveTag` directly, and the secret reaches origin.
- **Same gap:** `OwedTagPushes` (`internal/fabriccore/teardownchild.go:143-146`) pushes leftover local code tags unchecked.
- **Reached from:** `internal/battencli/cancel.go:872` and `:900`, and `internal/battencli/cleanup.go:193`.
- **Fix direction:** check code-store tag pushes before they are sent.

**F2. MEDIUM, design. `internal/fabricengine/pushclassified.go:363`, `internal/fabriccore/pushside.go:338`**
- **Summary:** a retry sends the old `CheckedTip`, so a newer commit already on origin turns a harmless race into a standing refusal.
- **Case:** lym checks c1, then an agent commits c2 and runs `git push`, which its instructions allow, before lym's push lands.
  - Sending c1 over c2 is rejected as non-fast-forward (confirmed on real git).
  - `HasUnpulled` compares HEAD (c2) with origin (c2) and answers false, so c1 is sent again until the backoff is spent.
  - `judgeRejection` then finds nothing lacking and records class `other`, which is not an owed class. `TargetRefused` keeps the pusher stopped until someone runs `lym fabric push`.
- **Before the diff:** the retry sent the branch itself, which was already up to date.
- **Fix direction:** treat origin already holding `CheckedTip` as landed, or read and check the tip again on a retry.

**F3. MEDIUM, design. `internal/fabricengine/ownerarchive.go:133-136`**
- **Summary:** a refusal over an uncommitted secret file gives a way forward that cannot work.
- **Case:** `commitUncommitted` is true and the worktree holds an untracked, unignored `.env`.
  - `commitUncommittedOffTip` (lines 151-168) puts it in a synthetic commit that no branch reaches.
  - The error names that commit and says to "rewrite the commits origin lacks", but no branch holds a commit to rewrite.
  - The hand-over, orphan-pair or bench-pair removal fails on every retry, and each retry can write a new synthetic commit.
- **Fix direction:** for that commit, tell the reader to move, delete or ignore the file.

**F4. MEDIUM, design. `internal/fabricengine/handover.go:148-153`, from `internal/fabriccore/handover.go:234-238`**
- **Summary:** the hand-over pushes the parent branch's tip under an owner archive tag unchecked.
- **Case:** the parent's own merge commit adds `config/.env` in its conflict resolution, and the pair's tip does not hold it.
  - The pair's own archive passes.
  - `handOverParent` sees one foreign merge commit at the tip and emits `ActionOwnerTag` for `parent.Tip`.
  - `runOwnerTag` tags and pushes it with no `refuseSecretFiles`.
- **Contradicts:** `pattern/PATTERN-fabric-boundary.md`, which now says an owner archive tag is checked.

**F5. LOW, design. `internal/fabricengine/secretfiles.go:96-98`, `internal/fabriccore/pushside.go:339-342`**
- **Summary:** two narrow races send a commit nobody checked.
- **Case (a):** `CheckedTip` is read, then HEAD is reset to its upstream before `HasUnpushed` runs. It answers false, the check is skipped, and the old `CheckedTip` is still pushed.
- **Case (b):** `CurrentBranch` fails in `readSide`, for example during a rebase, and succeeds again inside `PushRebaseFree`. The branch goes out unchecked.
- **Fix direction:** check whenever `CheckedTip` is set, and refuse a code side whose branch cannot be read.

**F6. LOW, design. `internal/fabricengine/pushclassified.go:481-482`**
- **Summary:** a landed push goes unrecorded when a commit is made during it.
- **Case:** `CheckedTip` c1 lands while HEAD moves to c2.
  - `recordPushIfAdvanced` (`internal/fabricengine/recordsgit.go`) finds HEAD still unpushed and records no `KindBranchPushed`.
  - Leaving c2 for the next push is now the intended behaviour, so this is a normal outcome. Only the `opts.ceiling` branch at lines 478-480 handles it.

**F7. LOW, design. `internal/loomcli/prepush.go:346-357`**
- **Summary:** one attempt can say both that the run is not paused and that it is.
- **Case:** both sides are rescued, the records rescue opens and the code rescue is refused over a secret.
  - Line 348 posts "the run is not paused", then line 354 pauses the run and posts that.
  - If the code refusal is joined with another rescue failure, `quiet` also hides that other failure from the notice.

## Tool calls (5 of 6; the first was refused by a guard and ran nothing)
1. Git check of the log framing: refused because of an `rm` on a variable path.
2. Read `taskbranchdiscard.go`, `teardownchild.go`, `recordPushIfAdvanced` and the `lymcwd` resolvers: the context had only their call sites.
3. Git check of `AddedPaths`' exact arguments, rerun: the context had no git output for them.
4. Searched for callers of the discard and for `failureClassOver`: neither was in the context.
5. Git check that pushing an older commit over a newer one is rejected, then cleanup.

Throwaway repositories created and removed: `.scratch/gitcheck-code-correctness`, `.scratch/gitcheck-code-correctness-2`.
