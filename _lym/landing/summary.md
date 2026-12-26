# Refuse a push that would publish a secret in a file's text

The check before a push read only file names, and only for code.
A token or a private key in a file of any other name went to origin, a run's records included, and a records repository may be public.
A raw `git push` passed no check at all, and two kinds of session were free to run one.

## What changes

- **Every push reads the text it would publish.**
  A push of code, records or the board, a rescue branch, an archive tag and a hand-over's code tip is refused
  when a commit origin lacks adds a private key block or a GitHub, Slack or Anthropic token,
  also when a later commit deletes it.
  A push that sends a replayed or changed tip checks that tip and sends exactly it.
- **The refusal** names the commit, the file, the line, the form and a fingerprint, and never prints the secret.
- **A fixture that only looks like a secret** passes once `fabric.secret_fixtures` lists its fingerprint.
  The key is hub-wide and committed on the board branch, and a task session is refused the write.
- **`lym fabric git-push [--dir <dir>] -- <git push arguments>`** runs a push by hand behind the same check.
  It takes any refspec, tag or deletion, and works in a repository outside a hub too, with the shipped patterns alone.
- **A raw `git push` is refused in every session.**
  The orch's, and a `lym shuttle run` that an orch or the operator starts, use the new verb;
  every other session is refused that one too.
  `AllowPush` in a launch spec now stands for the checked push.
- Every way forward that named a raw push now names the new verb, worded by `fabriclayout.HandPush`.
- `docs/security.md` keeps an open risk with what is left: forms the check does not know, commit messages, files git takes as binary,
  and a push made around the shell guard or in the operator's own shell.

## Design decisions

- Only forms that are certain by shape count, and a match needs 16 different characters, since a false refusal stops a run.
  A placeholder such as `ghp_xxxx…`, or a key's header with no key after it, passes.
- A key's fingerprint covers its whole body, since all keys of one kind can share their first line.
- File names are still checked for code pushes only.
  Records already refuse such names at commit, and the board may hold a document whose name matches a pattern.
- A run whose records push is refused over a secret pauses, as one whose code push is refused already did.
- The class and identifiers `secret_file` and `ErrSecretFile` keep their names, since failure records on disk hold the class.
- The check uses no git hook.

## Tests

- New package `internal/secretform`, with `TestFind_ReportsOnlyCertainForms` in `secretform_test.go` for which texts count,
  `TestLeafInvariant_StandardLibraryOnly` in `leaf_enforcement_test.go` for its import cap, and `testmain_test.go`.
  No other package's tests covered that area.
- Every other case is a row or a step in a test that already stood.

The test suites have not been run on this change.
The code was compiled and vetted, and `lym fabric git-push` was tried on a throwaway repository:
a token deleted by a later commit, a token added in a merge and a key in an ordinary file were refused,
and a clean branch, a tag and a tag's deletion went through.
Records and board pushes now send a named commit instead of the branch, so the push tests of `internal/fabricengine` matter most.

A session that is already running keeps the guard it started with until it is restarted.

## Merge danger

**Door:** two-way
**Blast radius:** push
