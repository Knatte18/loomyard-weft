```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, range 70f61e745..HEAD, read-only.

**Cases run**

`internal/gitrepo/addedtexts.go`
- `AddedTexts`, bad tip (`""`): returns `ErrInvalidSHA`. Correct.
- `AddedTexts`, git failure: the error is wrapped. Correct.
- `AddedTexts`, tip that names a blob: git prints nothing and exits 0, so no text is read. **Wrong for a hand push (F6).**
- `parseHunkHeader`, `@@ -1 +0,0 @@`, an omitted length and `@@@ … @@@`: correct.
- `patchHunk.open` and `take`, a pure deletion, `\ No newline` in the middle of a hunk, combined markers `+ `, `- ` and `++`, and an empty context line: counts are correct.
- `parseAddedTexts`, empty stdout, text that looks like `commit x` or `+++ ` inside a hunk, and a last run at the end of output: correct.
- `patchPath`, a tab suffix, octal-quoted names and `/dev/null`: correct.

`internal/gitrepo/handpush.go`
- `PushArgs`, a plain ref, a deletion, `=`, `--quiet` and `--no-porcelain`: correct. The silent forms end in `ErrNothingToPush`.
- `PushArgs`, `--no-dry-run`: **wrong (F1).**
- `PushArgs`, source moves during `admit`: **wrong (F2).**
- `PushArgs`, dry run rejected as non-fast-forward: the refusal still happens, but **its text loses the ref (F7).**
- `parsePlannedPush`, empty stdout, `To` and `Done` lines, and an empty source: correct.

`internal/secretform`
- `Find`, empty text, a placeholder, a short token, and JSON or doubly escaped breaks: correct.
- `Find`, `xoxe-1-…` and `xoxe.xoxp-1-…`: **missed (F5).**
- `keyBody`, header alone, encrypted headers, PGP checksum line, CRLF and `+`/`>` quoting: correct.
- `keyBody`, body added under a header that was already there: **missed (F3).**

`internal/fabricengine/secretfiles.go`
- `isRecordsCheckout`, `secretConfig`: weft, `_bolt` and code paths are correct.
- `secretCommits`: a failed read, no hits, and a failed config load each give the right result or error.
- `withoutFixtures`: a malformed fingerprint is an error, and a commit left empty is dropped. Correct.
- `withSecretFiles`: a commit with both kinds is merged, and a names-only commit is appended. Correct.
- `pushCheckedTip`: a detached HEAD, a missing branch (tip `""`) and a refusal push nothing. Correct.
- `pushRetriedTip`: correct with and without a ceiling.
- `readUnpushed`: a `CurrentSHA` failure becomes `SecretsErr` and a refusal, and "nothing unpushed" returns early. Correct.

Other `fabricengine` code
- `HandPush` in a hub, outside a hub and with no repository: correct.
- `runPush`, `PushRescue`, `archiveOwnerTip`, `runTakeoverPush`, `retryWeftPush`, `retryBoltPush`: a refused tip is not sent. Correct.
- `pushArchiveTag` for a refused **records** tag: the tag is not sent, but the **teardown outcome is wrong (F4).**
- `SecretFixtureFingerprints`, empty and malformed: correct.

`fabriccore`, `fabriclayout`, CLI and guard
- `SecretFileError`, files only, texts only and both: correct apart from the article (F9).
- `judgeSecrets`: correct.
- `HandPush` wording with an empty `dir` or `args`: correct.
- `git-push` verb, no `--dir`, a relative `--dir` and a nil `pushed`: correct.
- `sandboxedRoleRefusal`: correct.
- `handPushCommandPattern`, plain verb, after `&&` and after a flag: correct. A flag with a separate value: **missed (F8).**

**Findings**

**F1. BLOCKING, design: `internal/gitrepo/handpush.go:21`**
- `lym fabric git-push -- --no-dry-run origin main` pushes before the check runs.
- The caller's arguments follow `--dry-run --porcelain`, and git takes the last of a flag and its negation. The "dry run" is then the real push, and `admit` is asked only after the refs have landed. A refusal comes back with the secret already on origin.
- It is also run outside the remote-refs lock.
- I reasoned this from git's option handling and did not run it, since a push is refused here.
- Fix: refuse any argument that negates or abbreviates the negation of `--dry-run`, or build the real push from the parsed plan.
- Evidence: `internal/gitrepo/handpush.go:21` and `:32-39`.

**F2. MEDIUM, design: `internal/gitrepo/handpush.go:36-39`**
- The second push resolves its refs again, so a commit made while `admit` runs is sent unchecked. With `--all`, `--tags` or a wildcard, so is a ref created in that time.
- The doc comment admits it: "A source that moves while admit runs is sent as it then stands."
- It breaks the rule this diff adds to `pattern/PATTERN-fabric-boundary.md`: "A new push path runs the check on the commit it sends, and sends that commit."
- Fix: resolve each planned source to its SHA before `admit`, and push `<sha>:<destination>`, or compare the sources again and refuse on a move.

**F3. MEDIUM, design: `internal/secretform/secretform.go` (`Find`, `keyBody`) with `internal/fabricengine/secretfiles.go` (`commitsAddingSecretTexts`)**
- A real private key that replaces the body under an existing `-----BEGIN … PRIVATE KEY-----` line is pushed.
- `Find` sees one added run at a time and needs the header in that run. I checked in a throwaway repository: replacing a placeholder between an unchanged header and footer gives the hunk `@@ -2 +2,2 @@` with only the body lines added.
- Swapping a sample key for a real one, or rotating a committed key, takes this path.
- Fix: when an added run looks like key body, judge it with the file's preceding lines as the commit leaves them.

**F4. MEDIUM, design: `internal/fabricengine/remoteteardown.go:251-254` and `internal/fabricengine/archive.go:81`**
- A records archive tag that holds a secret now fails the teardown for good. Before this diff records tags were not checked.
- Only the code store's `LocalTags` are filtered through `publishableTags`. For records, each local tag still becomes an `ActionTagPush`, `pushArchiveTag` refuses it, and the failure stops the remaining steps as `ArchiveError`. Every later remote teardown of the slug fails on the same leftover tag.
- The way forward is also a dead end. `teardownFailures` uses `archiveTagPushOf` for records, with no publishable check, so it names a re-run and then a `lym fabric git-push` of the same tag. Both are refused. The code side avoids this through `codeTagPushOf`.
- Fix: filter the records tags and withhold the hand push the way the code side does, and give the operator a step that can clear the refusal.
- Evidence: `internal/fabricengine/remoteteardown.go:251-254`, `:408-431` and `teardownFailures`; `internal/fabriccore/teardownchild.go:146`, `:213` and `:294`; `internal/fabriccore/teardownjob.go:169-170`.

**F5. MEDIUM, design: `internal/secretform/secretform.go` (`tokenForms`, Slack)**
- Slack's rotating tokens pass. The pattern wants nine or more digits after `xox[abeoprs]-`, but a refresh token reads `xoxe-1-…` and a rotated access token `xoxe.xoxp-1-…` or `xoxe.xoxb-1-…`.
- The `e` in the character class therefore never matches a real token of its kind.
- The token shapes come from my knowledge of Slack's format, not from a file here.
- Fix: add the `xoxe` forms, with a row for each in the existing table.

**F6. LOW, design: `internal/fabricengine/handpush.go:29-37`**
- A hand push whose source names a blob or tree, such as `<blob-sha>:refs/tags/x` or a tag of a blob, passes unchecked.
- `git log` on a blob printed nothing and exited 0 in my throwaway repository, so no text is found and the push is admitted.
- Fix: refuse a source that does not peel to a commit.

**F7. LOW, design: `internal/gitrepo/handpush.go:23-28`**
- On a non-fast-forward, the ref and reason gathered from the dry run are dropped.
- They are wrapped in front of the error, but `mapPlainPushError` then builds its `ErrPushRejected` text from a stderr line alone. With `--porcelain` the per-ref lines go to stdout, so the message carries git's generic hint or error line and names no ref.
- Fix: put `planned.rejected` around the mapped error, not inside it.
- Evidence: `internal/gitrepo/push.go` (`mapPlainPushError`, `lastLineHolding`).

**F8. LOW, design: `internal/shellguard/push.go:67-71`**
- `lym fabric --dir /hub/main git-push -- origin main` passes the hand-push row.
- The pattern allows only words that open with `-` between `fabric` and `git-push`, so the value `/hub/main` ends the match. Cobra skips that value when it looks up the subcommand and still runs the verb; I reasoned that part and did not run it.
- The push stays checked for secrets, so what is lost is the limit on who may run it.
- Fix: let a flag take a value word, as `gitSubcommandIn` does for `-C`.

**F9. NIT, consistency: `internal/fabriccore/secretpush.go` (`SecretFileError`)**
- The message reads "a Anthropic token". Dropping the article fixes it for every form.

**Tool calls**
1. `internal/fabriccore/teardown*.go`, `takeover*.go` and the rest of `remoteteardown.go`: how a refused records tag ends a teardown was not in my context.
2. Throwaway repository `.scratch/gitcheck-code-correctness`, created and removed: git's real output for a replaced key body and for a blob tip.
3. `gitSubcommandIn`, the root's persistent flags, `RunStdin`, the archive failure sites and git's push manual: one hop beyond the manifest, for F8, F4 and F1.
