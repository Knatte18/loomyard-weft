```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **The check now covers records and board pushes, not only code.**
   - Covered: `pushClassified`, `pushRetriedTip`, `retryWeftPush`, `retryBoltPush`, `runTakeoverPush`, `runPush` and `PushRescue`.
   - Covered: `archiveOwnerTip`, `prePushCheck.pauseOnSecretFile`, the pusher docs, `outcomeClassOf`, `PATTERN-pair-remote` and `PATTERN-fabric-boundary`.
   - Not covered: the teardown's records tags (F1, F2) and `pushOwedRunCommits` with its caller (F3).
2. **`RawPushOwner` became `HandPush`, and the way-forward command text changed.**
   - Covered: `failedpush`, `seedpush`, `teardownjob`, `readoptstop`, `remoteleftover`, `cleanupremotewarp` and `destroy`, with their tests, plus the refusal spec, both orch role docs and `PATTERN-refusal-way-forward`.
   - Not covered: one negative assertion in `broadsync_test.go` (F4) and one fixture in `remotewarp_test.go` (F6).
3. **New `gitrepo.PushArgs` and `AddedTexts`.**
   - Covered: the pinned-method list and `PATTERN-gitrepo-client-boundary`.
   - Not covered: the package doc of `internal/gitrepo` (F5).
4. **`SwitchDenyPush` moved to the new `hand-push` row, and the `push` row became `SwitchNone`.**
   - Covered: both engines' switch maps, the manifest, settings and guards tests, `callerMayPush` and its test, `orchSpec` and its test, the `rows.go` switch doc, and the shellguard doc.
   - Covered: both edit directives and `burler-fix-self-check.md` stay true.
   - Covered: `deniedRecoveryForms` takes the new form from the table, and no scanned spec, stencil or skill I found offers that form.
5. **New config key `fabric.secret_fixtures`.** Covered: the template, `ConfigSpec` category, help text and pattern background. No other markdown file lists the fabric keys.
6. **New verb `git-push`.** Covered: both verb lists in `docs/overview.md`, the package doc, and the role guard with its table. `weftVerbNames` leaves it out correctly, since it needs no pair.
7. **`SecretFileError`, `SecretCommit` and `SecretKeys` shapes.** Covered: every caller. The commit side keeps its own `SecretKey`.
8. **Declared PATTERN changes and trailers.** The directive declares none and no commit carries a trailer, so nothing is owed. The removed role rule is F7.

**Findings**

- **F1. MEDIUM, design.** `internal/fabricengine/remoteteardown.go:252-253`
  - **Summary:** an archive tag withheld over a secret is filtered out for the code store only, so a records tag withheld the same way blocks every later remote teardown of that slug.
  - `pushArchiveTag` now refuses records tags too (`archive.go:81`). `readLocalSides` still passes only `facts.Code.LocalTags` through `publishableTags`.
  - `OwedTagPushes` then issues a push for the records tag. The `TeardownChild` doc says a failed owed tag "ends the job before any delete on origin".
  - `PATTERN-fabric-boundary` says "an archive tag so refused stays local", which describes withholding, not a job that fails each time.
  - **Evidence:** `internal/fabricengine/remoteteardown.go:246-256`, `internal/fabriccore/teardownchild.go:125-165`.

- **F2. MEDIUM, design.** `internal/fabricengine/remoteteardown.go:453`
  - **Summary:** the failure notice of a records teardown offers a hand push that the same check refuses.
  - For a discard, `codeTagPushOf` returns nil when the push would publish a secret. For a removal, the unchecked `archiveTagPushOf` is still used.
  - A records archive refused over a secret therefore says to run the removal again, then push the tag with `lym fabric git-push`. Both are refused again.
  - **Fix:** apply the publishable check to the records tag too.
  - **Evidence:** `internal/fabricengine/remoteteardown.go:407-429` and `448-454`, `internal/fabriccore/teardownjob.go:121-126`.

- **F3. MEDIUM, design.** `internal/pairteardown/handover.go:356-358` and `:324`
  - **Summary:** a secret in the prime's records now makes a hand-over skip the pair's push without any error.
  - `pushOwedRunCommits` pushes the prime's records first and returns on error, so the pair's `PushRun` never runs. The caller then ignores `ErrSecretFile` and goes on.
  - Before the diff only the code side could return that error, so by then the prime's records had been sent. Now a secret in the prime's records, possibly from another run, leaves this pair's clean commits off their branches while the hand-over finishes.
  - The changed doc says the refusal "leaves that tip on this machine", which names only the refused tip.
  - The owner archive tags still carry clean pair tips to origin, so the loss is of the branch push, not of the commits.
  - **Evidence:** `internal/pairteardown/handover.go:319-327` and `354-372`.

- **F4. MEDIUM, consistency.** `internal/fabricengine/broadsync_test.go:615`
  - **Summary:** an existing assertion can no longer fail.
  - The test holds that a withheld tag's way forward names no hand push, through `strings.Contains(pending[0].WayForward, "push origin")`.
  - The hand push now reads `lym fabric git-push --dir <dir> -- origin refs/tags/…`, which never contains `push origin`. A regression that names the hand push would pass.
  - **Fix:** assert on `fabriclayout.HandPushVerb` or the literal `git-push`.
  - **Evidence:** `internal/fabricengine/broadsync_test.go:597` and `615`, `internal/fabriclayout/pushtypes.go:67-76`.

- **F5. LOW, consistency.** `internal/gitrepo/doc.go:56`, `:63`, `:110` and `:123`
  - **Summary:** the package doc states rules for every push that `PushArgs` breaks, and the diff does not update it.
  - Line 56 says push methods transfer outside the lock. `PushArgs` holds the lock through the transfer.
  - Line 63 says a push goes out in the repository's push round. `PushArgs` does not use the round.
  - Line 110 says every push names its branch explicitly. `PushArgs` accepts a push with no arguments.
  - Line 123 says every push that lands leaves a trace line naming the ref and its tip. `PushArgs` never calls `traceLandedPush`, so a ref moved by hand cannot be found that way.
  - `PATTERN-gitrepo-client-boundary` was updated for the lock and points to this doc.
  - **Evidence:** `internal/gitrepo/doc.go:56-123`, `internal/gitrepo/handpush.go:20-44`.

- **F6. NIT, consistency.** `internal/fabriccore/remotewarp_test.go:154-155`
  - **Summary:** the fixture still words the refusal as `delete it by hand with: git push origin --delete gone`, which `destroy.go:685` no longer produces.
  - The test passes, since the text is only passed through. It shows a way forward that `PATTERN-refusal-way-forward` now forbids.

- **F7. LOW, consistency.** `pattern/PATTERN-fabric-boundary.md:47-51`
  - **Summary:** the diff deletes the rule "A role needing a push gets a lym verb that runs the check, never the exemption", and neither the board entry nor a commit message says why.
  - Its reason partly went away, since the exempted verb now runs the check. The rule also kept `AllowPush` from spreading to other roles, and nothing now says that.
  - **Fix:** restate it as no further role getting `AllowPush`, or give the reason for dropping it.
  - **Evidence:** diff piece `020-pattern.diff:39`.

**Tool calls**

1. Searched `PATTERN.md`, the switch docs in `rows.go`, `orchSpec`, the guard tests and markdown mentioning secrets. My context lacked the `AllowPush` tests and the rule entries' text in the file itself.
2. Searched role docs, stencils, specs, plugins and tests for push wording and verb lists. My context lacked the test assertions on the old command text.
3. Read `HandOverOwnedElsewhere`, the pause code in `loomcli`, the board sync, and the uses of `ActionTagPush` and `ErrArchiveFailed`. My context had only their diff lines.
4. Read `pushOwedRunCommits`, the hand-push builders' call sites, `OwedTagPushes` and `TeardownChild`, the push lines of `gitrepo/doc.go`, and the codex `hookcmd_test.go`. These were one hop past the manifest.

I created no throwaway repository, changed no file and ran no test.
