---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/handpush.go:21
    summary: "`lym fabric git-push -- --no-dry-run origin main` makes the dry run the real push, so the refs land before the secret check runs"
    fix: "In `PushArgs`, before the dry run, return an error for any argument that starts with `--no-d` and is not `--no-delete`. That covers `--no-dry-run` and every abbreviation git accepts. The error says the check needs git's dry run, so the push takes no flag that negates it. Add a case to the `handPush` step of `internal/gitrepo/push_integration_test.go`: `PushArgs` with `--no-dry-run`, `origin` and `by-hand`, before the branch is pushed, returns an error, never calls `admit`, and leaves origin without `refs/heads/by-hand`."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/handpush.go:36
    summary: "`PushArgs` resolves its refs again for the real push, so a commit made during the check is sent unchecked, against the rule the diff adds to PATTERN-fabric-boundary that a new push path sends the commit it checked"
    fix: "In `PushArgs`, resolve every planned source to its object name after the dry run and pass those names to `admit`, so the check reads fixed commits. Under the remote-refs lock, just before the transfer, repeat the dry run and resolve its sources again, and return an error that asks for a new run when the refspecs or object names differ. A small window between that comparison and git's own read stays. Name `PushArgs` and that window as the one exception beside the sentence `A new push path runs the check on the commit it sends, and sends that commit.` in `pattern/PATTERN-fabric-boundary.md`, and replace the doc sentence `A source that moves while admit runs is sent as it then stands.` The `handPush` test step asserts ref names as sources today, so its expected sources change to the tips."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/secretfiles.go#commitsAddingSecretTexts
    summary: "A private key that replaces the body under an unchanged BEGIN line is pushed, since the check needs the header inside the added run"
    fix: "Make the check find a key whose header the commit did not add. In `internal/secretform`, export a function that reports whether a text holds lines of a key body (reuse `keyLinePattern`, `minKeyLength` and `minDistinctBytes`), and let `Find` also return the line a private key's body ends on. In `commitsAddingSecretTexts`, when an added run holds such lines and no private key was found in it, read the file as the commit leaves it with `repo.FileAtRevision(run.Commit, run.Path)`, run `secretform.Find` on it, and keep each private key whose lines overlap the run's lines. Report a key once per commit and file. Read the file once per commit and path. Extend the `SecretTextIsRefusedUntilTheHubListsItsFingerprint` case of `internal/fabricengine/broadsync_test.go` with a commit that replaces a placeholder body between an unchanged header and footer, with the key text put together at run time."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/secretform/secretform.go:33
    summary: "The token patterns miss current formats of two services the board entry names: GitHub's stateless `ghs_` installation tokens and Slack's rotated `xoxe` tokens"
    fix: "In `tokenForms`, give `ghs_` its own alternative that admits dots, underscores and dashes, such as `ghs_[A-Za-z0-9._-]{36,}`, the pattern GitHub recommends for old and new tokens. For Slack, add `xoxe-[0-9]-[A-Za-z0-9-]{20,}` and `xoxe\\.xox[bp]-[0-9]-[A-Za-z0-9-]{20,}`. The prefixes are documented, but the exact lengths and characters after them are unverified, so check Slack's token rotation page before fixing the minimum. Add one row per new form to the table of `TestFind_ReportsOnlyCertainForms`, put together at run time, and keep the placeholder rows passing."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/remoteteardown.go:252
    summary: "A records archive tag refused over a secret fails every later remote teardown of its slug, and the notice names a hand push that the same check refuses"
    fix: "In `readLocalSides`, pass `facts.Records.LocalTags` through `r.publishableTags(r.recordsRoot, ...)` as the code store's tags are. Move the `holdsPublishableCommit` test from `codeTagPushOf` into `archiveTagPushOf`, after its check for an empty tip or dir, delete `codeTagPushOf`, and call `archiveTagPushOf` at its two call sites, in `teardownFailures` and in `internal/fabricengine/pendingteardown.go:200`. A refused archive of the job's own tip must still end the job before the delete on origin. Correct the doc comments of `readLocalSides`, `publishableTags` and `archiveTagPushOf`, which name the code store alone."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/pairteardown/handover.go#pushOwedRunCommits
    summary: "A secret in the prime's records makes a hand-over skip the push of the run's own pair, with no error, since the caller ignores the refusal"
    fix: "In `pushOwedRunCommits`, when the prime's `PushRun` returns an error that `errors.Is` matches to `fabricengine.ErrSecretFile`, keep it and go on to the pair's push; return any other error at once as today. Return a later error other than a secret refusal by itself, so the caller's `ErrSecretFile` test cannot hide it, and return the kept refusal when nothing else failed. State this in the function's doc comment."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/broadsync_test.go:615
    summary: "The assertion that a withheld tag's way forward names no hand push can no longer fail, since the new command text never holds `push origin`"
    fix: "Replace `strings.Contains(pending[0].WayForward, \"push origin\")` with `strings.Contains(pending[0].WayForward, fabriclayout.HandPushVerb)`; the file already imports `fabriclayout`. Unverified: that the test then fails when the publishable check is dropped from the hand push, so check that once by hand."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/fabricengine/handpush.go:23
    summary: "Outside a hub the refusal says a harmless text passes once `fabric.secret_fixtures` lists it, but `HandPush` reads no config there, so the named step does nothing"
    fix: "Give the refusal only steps that work. In `HandPush`, build the refusal outside a hub with empty `SecretKeys`, and let `SecretFileError` leave out the clause of a key that is empty. Say there instead that the operator can push a harmless text from their own shell, which is the one way left since every session is refused a raw push. `secretRefusal` takes no keys today, so give it a parameter for them. State the bound in the `git-push` help text in `internal/fabriccli/handpush.go`, which now promises the key everywhere."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabriccore/secretpush.go#SecretFileError
    summary: "The way forward of a refused records or board push names no command for the fixture key, and asks for a history rewrite without saying whose step it is, though the orch may not commit in a pair's worktrees"
    fix: "In `SecretFileError`, name the command beside the key: `lym config fabric --set` with the key, run from the prime worktree, and say that the new value must keep the fingerprints already listed, since `--set` writes the whole value. In `SecretFileWayForward`, say that the rewrite in a records or board checkout is the operator's step. The function gets only the path, so pass it whether the checkout is one of records; its callers are `secretRefusal` in `internal/fabricengine/secretfiles.go` and `FailedPushWayForward` in `internal/fabriccore/failedpush.go`, which knows the side from `f.Repo`. Print the sentence about renaming a file only when a file was refused. Update the expected texts in the `fabriccore` tests."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/handpush.go#parsePlannedPush
    summary: "A hand push can send objects the check never reads: a blob or tree source, a `:/text` source read as a deletion, and submodule commits pushed by `--recurse-submodules`"
    fix: "In `parsePlannedPush`, split the refspec at its last colon with `strings.LastIndex`, since a source such as `:/fix` opens with one and is now taken for a deletion. In `PushArgs`, refuse a source for which `r.HasCommit(source)` is false, with an error saying that only commits and tags of commits can be checked. Put `--recurse-submodules=no` ahead of the caller's arguments in both git calls, and refuse a caller's `--recurse-submodules` with the value `on-demand` or `only`."
  - id: F11
    severity: LOW
    class: design
    origin: handler
    location: internal/fabricengine/secretfiles.go#secretCommits
    summary: "A push by hand to a remote other than origin skips every commit origin already holds, so a secret in a private origin can reach a public second remote unchecked, and no text says so"
    fix: "State the bound where the check is described: in the `git-push` help text in `internal/fabriccli/handpush.go`, in the doc comment of `HandPush` in `internal/fabricengine/handpush.go`, and in the item `Secrets the push check does not know.` of `docs/security.md`. Say that the check reads the commits origin lacks, whatever remote the push names."
  - id: F12
    severity: LOW
    class: design
    origin: handler
    location: internal/gitrepo/addedtexts.go#AddedTexts
    summary: "A plain text file that a tracked `.gitattributes` marks `-diff` or `binary` is never scanned, since git prints no lines for it"
    fix: "Run the log with the global option `--attr-source` set to the empty tree's object name, ahead of `log`, so tracked attributes do not hide text; git's own test for binary content still applies. I checked in a throwaway repository on git 2.53 that this prints the lines of a file marked `-diff`. Unverified: git 2.43, the floor in `internal/toolfloor`, and a repository with SHA-256 names, whose empty tree has another name. If either fails, instead name files marked by attributes beside `files git takes as binary` in `docs/security.md` and in the doc comment of `AddedTexts`."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/handpush.go:23
    summary: "A hand push rejected in the dry run names no ref, since `mapPlainPushError` rebuilds the text from stderr and drops the refs and reasons parsed from stdout"
    fix: "In `PushArgs`, map the error first and put the rejected refs around the result: `err = mapPlainPushError(err)`, then wrap it with `strings.Join(planned.rejected, \"; \")` and `%w` when any ref was rejected."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/push.go#handPushCommandPattern
    summary: "`lym fabric --dir <dir> git-push` passes the hand-push row, since the pattern allows no value word after a flag"
    fix: "In `handPushCommandPattern`, let the `--dir` flag take a value word after a space or an equals sign, built from `scope.argument()` as `gitSubcommandIn` in `internal/shellguard/amend.go` does for `--git-dir`. Add a denied row for `lym fabric --dir /hub/main git-push -- origin main` to `TestRows_PatternsDenyAndAllow`. Unverified: that cobra runs the verb for that word order; I did not run it."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/doc.go:56
    summary: "The package doc still says every push transfers outside the lock, joins the push round, names its branch and leaves a trace line, and `PushArgs` does none of these"
    fix: "Name `PushArgs` as the exception in the bullets on `HoldRemoteRefs` and the push round and in the Push section. Make the trace claim true instead of excepting it: after the transfer in `PushArgs`, log one `gitrepo: push landed` line with the checkout and the refspecs sent, as `traceLandedPush` in `internal/gitrepo/push.go` does for other pushes."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: pattern/PATTERN-fabric-boundary.md:40
    summary: "The rule text says every push of a records or board branch is checked, but `pushCloneSeed` pushes both for a `--single-repo` clone with no check"
    fix: "Add to that bullet that the seed push of a `--single-repo` clone, `pushCloneSeed` in `internal/fabricengine/destroy.go`, makes no check. Unverified: what the seed's commits hold, which I did not read. If they can hold text that lym did not write, call `refuseSecretFiles` on `recordsTip` and `boardTip` before the first push there instead, and end through `fail`."
  - id: F17
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: pattern/PATTERN-fabric-boundary.md:51
    summary: "The diff drops the rule that a role needing a push never gets the exemption, which no goal point asks for"
    fix: "Add after the bullet on `lym fabric git-push`: `No other role gets AllowPush: one that needs a push gets a lym verb that runs the check.` with `AllowPush` in backticks."
  - id: F18
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/fabriccore/secretpush.go#SecretFileError
    summary: "The refusal reads \"a Anthropic token\""
    fix: "Drop the article from the format string, so it reads `%s at %s:%d (fingerprint %s)`."
  - id: F19
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccore/remotewarp_test.go:154
    summary: "The case `ARefusalReasonIsCopied` still quotes a raw `git push` way forward that `destroy.go` no longer produces"
    fix: "Replace the text in both places of the row with a neutral reason, such as `1 commit(s) not landed`, since the row only checks that the reason is copied."
---

# Code review, round 1

The check covers lym's own pushes of code, records and the board, and every retry sends the tip it checked.
Three gaps block.
Two are in the new push by hand, and the third lets a private key through in a common kind of edit.

I ran no test suite.
A `git push` is refused in this session, so F1 rests on git's documented option rules and the code, not on a run.
I checked git's patch output, attributes and odd sources in a throwaway repository, now removed.

### [BLOCKING] A caller's flag turns the dry run into the real push

**Location:** `internal/gitrepo/handpush.go:21`
**Issue:** The caller's arguments follow `--dry-run --porcelain`.
Git lets `--no-<option>` negate a long option, and the later one wins, so `--no-dry-run` makes the first call push for real.
`admit` then runs after the refs have landed, and a refusal comes too late.

### [BLOCKING] The push by hand does not send the commit it checked

**Location:** `internal/gitrepo/handpush.go:36`
**Issue:** The second call names refs, not commits, so git reads them again.
A commit or ref made while the check runs is sent unread.
The doc comment admits it, and the diff's own rule in `PATTERN-fabric-boundary` forbids it.

### [BLOCKING] A key put under an existing header is not seen

**Location:** `internal/fabricengine/secretfiles.go#commitsAddingSecretTexts`
**Issue:** `Find` needs the BEGIN line in the same added run.
When a commit replaces a placeholder or an old key, the header and footer stay unchanged, and git prints only the body as added.
The throwaway repository showed the hunk `@@ -2 +2,2 @@` with body lines alone.
A real key put in place of a sample one is pushed.

### [MEDIUM] Current GitHub and Slack token formats pass

**Location:** `internal/secretform/secretform.go:33`
**Issue:** GitHub's changelog of 2026-10-02 says installation tokens are now `ghs_` followed by a JWT.
GitHub recommends a pattern that also admits dots, dashes and underscores, and this one takes only letters and digits.
Slack's rotated tokens open with `xoxe-1-`, `xoxe.xoxb-1-` or `xoxe.xoxp-1-`, and the pattern wants nine digits there.
Sources: [GitHub changelog](https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out/), [Slack token rotation](https://docs.slack.dev/authentication/using-token-rotation).

### [MEDIUM] A refused records tag blocks its teardown for good

**Location:** `internal/fabricengine/remoteteardown.go:252`
**Issue:** `pushArchiveTag` now refuses records tags too, but only the code store's tags are filtered first.
A leftover records tag with a secret fails the job at its first step each time.
The notice then names a re-run and a push by hand, and both are refused.

### [MEDIUM] A hand-over can skip the pair's push silently

**Location:** `internal/pairteardown/handover.go#pushOwedRunCommits`
**Issue:** The prime's records go first, and a refusal there returns before the pair's push.
`HandOverOwnedElsewhere` ignores that error and goes on.
A secret from another run in the prime's records thus keeps this pair's clean commits off their branches.
Its owner archive tags still reach origin.

### [MEDIUM] A test assertion can no longer fail

**Location:** `internal/fabricengine/broadsync_test.go:615`
**Issue:** It looks for `push origin` in the way forward.
The new command reads `git-push --dir <dir> -- origin ...`, which never holds that text.

### [MEDIUM] The fixture step does nothing outside a hub

**Location:** `internal/fabricengine/handpush.go:23`
**Issue:** `HandPush` checks a repository outside a hub with an empty config.
The refusal still tells the reader to list the fingerprint in `fabric.secret_fixtures`.

### [MEDIUM] The way forward for records and the board is not clear enough to act on

**Location:** `internal/fabriccore/secretpush.go#SecretFileError`
**Issue:** The text names the config key but no command, and `lym config --set` writes a whole value.
It also asks for a rewrite of unpushed commits.
`orch-role.md` forbids the orch to commit in a pair's worktrees, so for records that step is the operator's, and the text does not say so.

### [LOW] Some hand-push sources are never read

**Location:** `internal/gitrepo/handpush.go#parsePlannedPush`
**Issue:** `git log` on a blob printed nothing and exited 0, so such a source is admitted.
A source such as `:/fix` resolves to a commit, but the cut at the first colon makes it look like a deletion.
`--recurse-submodules=on-demand` also pushes submodule commits.

### [LOW] Another remote is judged by what origin holds

**Location:** `internal/fabricengine/secretfiles.go#secretCommits`
**Issue:** Only `refs/remotes/origin/*` is hidden from the walk, whatever remote the push names.
That suits origin, but a second remote gets origin's old commits unread.

### [LOW] An attribute can hide a text file from the check

**Location:** `internal/gitrepo/addedtexts.go#AddedTexts`
**Issue:** With `conf.txt -diff` in `.gitattributes`, git printed `Binary files /dev/null and b/conf.txt differ` for a text file.

### [LOW] A rejected hand push names no ref

**Location:** `internal/gitrepo/handpush.go:23`
**Issue:** The refs and reasons are wrapped inside the error, and `mapPlainPushError` then keeps only a line of stderr.

### [LOW] A flag with a value gets past the hand-push row

**Location:** `internal/shellguard/push.go#handPushCommandPattern`
**Issue:** Only words that open with a dash may stand between `fabric` and `git-push`.
The push is still checked for secrets, so only the limit on who may run it is lost.

### [LOW] The gitrepo package doc is stale

**Location:** `internal/gitrepo/doc.go:56`
**Issue:** Four of its statements about every push do not hold for `PushArgs`.
The missing trace line also means a ref moved by hand cannot be found from the logs.

### [LOW] The clone seed push is an unnamed exception

**Location:** `pattern/PATTERN-fabric-boundary.md:40`
**Issue:** `pushCloneSeed` sends a records branch and a board through `UpdateRemoteBranchLeased` with no check.

### [LOW] A rule on the push exemption was dropped

**Location:** `pattern/PATTERN-fabric-boundary.md:51`
**Issue:** The new text says who holds `AllowPush`, but no longer that no other role may get it.

### [NIT] Wrong article in the refusal

**Location:** `internal/fabriccore/secretpush.go#SecretFileError`
**Issue:** The format puts `a` before every form.

### [NIT] A test row quotes a retired way forward

**Location:** `internal/fabriccore/remotewarp_test.go:154`
**Issue:** The row passes, but it shows a raw push that `PATTERN-refusal-way-forward` now forbids.

## Rejected

- Missing test for a text secret on the board side: the board goes through the same `readUnpushed` and `judgeSecrets` as records, which a test covers.
- Missing test for a text secret on a retried push: the retry calls the same `refuseSecretFiles`, and `ARetryChecksTheTipItSends` pins that call.
- A key quoted with line numbers in front of each line is missed: true of the pattern, but a looser pattern would match less certain text, which the board entry warns against.
- A repository with no tracking refs is scanned over its whole history: all of it is unpublished there, so the check is right to read it.
