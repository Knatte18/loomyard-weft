# Refuse a push whose content holds a secret

The check before a push read file names only, so a token or private key in a file of any other name was published,
and a records repository may be public.
A raw `git push` passed no check at all.

## What changes

- A push of code, records or the board is refused when a commit origin lacks adds a private key
  or a GitHub, Slack or Anthropic token, also when a later commit deletes it.
  The error names the commit, file, line, form and a fingerprint, never the secret.
  The new leaf package `internal/secretform` holds the forms.
- Rescue branches, archive tags (records' included), hand-over pushes and the seed of a new single-repo clone
  pass the same check.
  A tag that would publish a secret stays local.
  The check on file names still applies to code alone.
- A raw `git push` is now refused in every session, the ones that were exempt included.
- The new `lym fabric git-push -- <git push arguments>` is the way to push by hand.
  It runs the check, works outside a hub too, and is refused in every session that may not push by hand.
  Refusal messages and the orch role texts name it instead of `git push`.
- A new config key, `fabric.secret_fixtures`, lists the fingerprints of texts that only look like secrets.
- A hand-over whose push of the prime's records is refused over a secret still pushes the pair.

## Design decisions

- Only forms that are certain by shape match, since a false refusal stops a run.
  A placeholder such as a run of one character does not match.
- A fixture is allowed by fingerprint, recorded in the hub's config, not by path or by a marker in the file.
- The check uses no git hook.
- A commit that changes only the body of a private key is still found,
  because the file is then read whole as that commit leaves it.
- `lym fabric git-push` checks fixed commits, then compares the refs once more before the transfer.
  A ref that moves between that comparison and git's own read is sent unchecked.
  It refuses flags that would defeat the check, such as `--no-dry-run` and pushing submodules.

## What is still not covered

Passwords and other services' tokens, commit messages, files git takes as binary,
and a `git push` that gets around the shell guard or comes from the operator's own shell.
The check reads the commits origin lacks, whatever remote the push names.
`docs/security.md` states this.

## To check by hand

- In `internal/fabricengine/broadsync_test.go`, check that the assertion that a pending teardown names no push by hand
  can fail: it now looks for the new verb's name.
- No test covers that a hand-over still pushes the pair when the push of the prime's records is refused over a secret
  (`pushOwedRunCommits` in `internal/pairteardown/handover.go`).
- Check that a refusal outside a hub names no fixture key, which would have no effect there
  (`HandPush` in `internal/fabricengine/handpush.go`).
- Check that the way forward for a refused records or board push can be followed:
  it asks for a rewrite of the unpushed commits and leaves that step to the operator
  (`SecretFileWayForward` in `internal/fabriccore/secretpush.go`).
- Check that a refused records tag does not block the remote teardown:
  `readLocalSides` in `internal/fabricengine/remoteteardown.go` now leaves such a tag out.
- The lengths and characters the patterns require of Slack's rotated `xoxe` tokens are unconfirmed
  (`tokenForms` in `internal/secretform/secretform.go`).
- No test covers the check of a single-repo clone's seed (`refuseSecretSeed`).
- `AddedTexts`, which keeps tracked attributes from hiding a file, was not run on git 2.43
  or on a SHA-256 repository.
- The guard refuses `lym fabric --dir <dir> git-push`, but that the command itself accepts this word order was not run.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose limits this change edits, was not run.
  Run `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
