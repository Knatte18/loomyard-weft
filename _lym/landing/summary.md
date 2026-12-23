# Refuse to push code commits that add a secret file

Commits made with plain `git commit` were not checked for secret files,
so a `.env` or `*.pem` on a code branch could reach origin while the run was still going.

A code push is now refused when a commit that origin lacks adds a file matching a built-in secret pattern
or one from `fabric.secret_paths`, also when a later commit deletes the file.
The error names each commit, file and pattern and says how to rewrite the commits.
A refusal in the background pusher also pauses the run, with a pause of its own even when the whole hub is paused.

## Design decisions

- **What counts as unpushed.** A commit is checked when it is not reachable from any `origin` tracking ref.
  A file added only by a merge's conflict resolution counts (`gitrepo.Repo.AddedPaths`).
  A push whose commits cannot be checked is refused.
- **Other ways to origin.** Rescue branches, owner archive tags, the owed tip of a hand-over,
  and the archive tags of a discard or an earlier teardown are checked too.
  Where a tag or tip would publish a secret file, the commits stay on this machine.
  A hand-over still finishes, and leaves alone a parent branch whose tip would publish one.
- **The batch check is gone.** Weaver no longer refuses to record a batch over a secret file,
  and `secret_file` is no longer an attempt outcome.
  The file is caught at the push instead.

## To check by hand

- An agent's own plain `git push` is not checked, so that way to origin stays open
  (`pattern/PATTERN-fabric-boundary.md`).
- Cancelling or discarding a run whose push was refused must not publish the file through an archive tag
  (`DiscardOriginRule` in `internal/fabriccore/taskbranchdiscard.go`,
  `publishableTags` in `internal/fabricengine/remoteteardown.go`).
  Tests in the diff cover the discard.
- The push refusal must name the key in full, as `fabric.secret_paths`
  (`SecretFileError` in `internal/fabriccore/secretpush.go`, its callers in `internal/fabricengine/secretfiles.go`).
- A refusal while the whole hub is paused must still leave the run paused once that pause lifts
  (`pauseOnSecretFile` in `internal/loomcli/prepush.go`, `pauseRun` in `prePushCheckOf`).
  A test in the diff covers `pauseRun`.
- A secret file in the code tip, committed or not, must not stop a hand-over
  (`archiveOwnerTip` in `internal/fabricengine/ownerarchive.go`, `HandOverOwnedElsewhere` in
  `internal/pairteardown/handover.go`).
  A test in the diff covers the committed case, and none covers an uncommitted file.
- No test covers these:
  the check of the parent's tip in `readParentAhead`,
  posting the notice of a failed pause only once,
  and the notice `postWithheldTag` posts.
- A push retried after a transport failure sends the commit checked before the first attempt,
  even if the branch was amended meanwhile (`SendLimit`).

## Merge danger

**Door:** two-way
**Blast radius:** fabric
