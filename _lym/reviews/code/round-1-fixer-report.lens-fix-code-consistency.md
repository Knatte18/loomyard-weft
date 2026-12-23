```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking the fix's change set for siblings, callers, docs and sets left unchanged.

**Sets left unchecked**
- F2: I did not rerun the search for `secret_paths` wording. `commit.go` was left as it is on purpose, and the gate passed.
- F3: I did not read the comments around the two `ArchiveOwnerTips` calls in `internal/pairteardown/leftover.go`.
- F4, F7, F9: no separate search; I relied on the files already in context.
- F1 (push sites), F5 and F8 showed no further member beyond what follows.

**Findings**

1. **MEDIUM: a failed or pending discard still tells the reader to push the withheld tag by hand (F1's set).**
   - `teardownFailures` (`internal/fabricengine/remoteteardown.go:401`) builds `archiveTagPushOf(reader, job.Worktree, job.Slug, job.TaskTip)` for every failed discard, with no secret check. `pendingteardown.go` (the `TeardownKindDiscard` case) does the same with `record.TaskTip`.
   - `ArchiveTagPush.before` words it as "push the archive tag with `git -C … push origin refs/tags/archive/<slug>/<tip>:…`, then …".
   - With `LocalTipWithheld`, a failed origin-tag push or a refused origin delete therefore mails a command that publishes the secret file. `git push` runs no check.
   - This contradicts the changed bullet in `pattern/PATTERN-fabric-boundary.md`: "a tip that would publish such a file stays under its local tag".

2. **LOW: the `prePushCheckOf` doc comment is now false for one stop** (`internal/loomcli/prepush.go`).
   - It still says "A stop that would pause a run a pause already covers leaves the run as it is."
   - The secret-file stop now goes through `pauseRun`, which adds the run's own pause under a hub pause.

3. **LOW: the `HandOverTips` doc comment is stale** (`internal/fabricengine/handover.go`).
   - It says "archives the local tips origin lacks under owner archive tags" and "The hand-over mark is written last, after every tag landed."
   - A withheld code tag is never pushed, and the mark is still written.

4. **LOW: the file header of `internal/fabricengine/ownerarchive.go` is stale.**
   - It says "Each tip origin lacks is tagged and the tag pushed with no branch push."
   - A code tip with a secret file is now tagged and not pushed.

**Tool calls**
- grep for `ArchiveTagPush` and `FailedTeardownSteps`: the hand-push builder was only partly in context.
- grep for tag and commit push sites: context held no full list.
- grep of `pattern`, `contracts` and `docs` for `secret_file` and owner archive: those docs were not in context.
- sed of `pendingteardown.go`, `teardownjob.go`, `failedpush.go` and `PATTERN-pair-remote.md`: none of these spans had been read.
- grep for `ArchiveOwnerTips` and `ActionOwnerArchive` callers: their claims were not in context.
- sed of `takeoverwrite.go` and `beamcli/ownerarchive.go`: neither had been read.

I created no throwaway repositories.
