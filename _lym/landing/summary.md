# Refuse to push a code commit that adds a secret file

A secret file, such as `.env` or `*.pem`, could reach origin in a commit made with plain `git commit`.
Only fabric's own commits and Weaver's batches were checked.
Fabric now checks at the push, which covers every commit on a code branch whoever made it.

## What changes

- A push of a code branch reads each commit that origin lacks.
  It is refused when one adds a path `internal/secretpath` matches or one `fabric.secret_paths` names, also when a later commit deletes the file.
  A file added in a merge commit counts too.
- The refusal has its own failure class, `secret_file`, and names each commit, file and pattern with the way forward.
- A refused push or rescue from a pair's pusher pauses the run and posts the refusal with the resume command.
- A rescue branch and an owner archive tag of the code side are refused the same way.
  A hand-over leaves out a code tip that would publish a secret file.
- Weaver's own batch check is gone, with its `secret_file` outcome and the `SecretPaths` seam.
  A batch that adds a secret file is now recorded, and its push is refused.

## Design decisions

- The push sends exactly the commit that was checked, so a commit made meanwhile waits for the next push.
- A check that cannot run, for example over a malformed `fabric.secret_paths`, refuses the push.
- The prime's code branch is checked too, so a landing cannot publish the file ahead of the task branch.
- "Origin lacks" is read from the local tracking refs of `origin`.
- There is no exemption for a harmless file whose name matches a pattern, such as `credentials.go`.
  It must be renamed, as fabric's own commits already require.

## Left open

- An agent's own `git push` runs none of this, and agents may still push their own worktree's commits that way.
- A refusal met by `lym fabric push` run by hand is recorded and mailed, but it does not pause the run.

## Tests

No new top-level test.
New rows in `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`, `TestPushSide`, `TestPrePushCheckGuard` and `TestPusherDeps` cover the refusal and the pause.
`TestLocalWrites` covers the read of added paths, merge commits included.
The owner archive and hand-over checks have no test of their own.
The rows that drove Weaver's check are removed with it.

## Merge danger

**Door:** two-way
**Blast radius:** pushes
