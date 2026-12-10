```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for every caller, test, doc and rule that reads or asserts it, and checked whether each is still right.

**Per change: what reads it, and whether it is covered**

1. **gitexec confinement** (`confinedArgs` in `runAttempt`: hooksPath, fsmonitor, the per-key `-c` overrides, the no-ext-diff and no-textconv flags).
   - Production callers all go through `runAttempt`: gitrepo's `run*` methods, fabricengine, and housekeeping. **Covered.**
   - `configuredURL`, `probeGitVersion` and `listConfig` start git unconfined. The `gitexec.go` doc and `doc.go` say "every child but a `git config` call", so their wording is wider than the code. Finding F3.
   - quarry's `gitsrc` starts git raw, outside gitexec. The pattern says "every git child". Finding F3.
   - Tests that plant a `pre-receive` hook on a bare origin still work. I checked in a throwaway repository: `-c core.hooksPath` does not reach the local origin's receive-pack, so its own hooks still run. The tests are `pairteardown/handover_integration_test.go:172-182` and `:660-668`, `pairteardown/leftover_integration_test.go:119-131`, `battencli/teardownpush_integration_test.go:113-121` and `runpusher/newdeps_conditions_integration_test.go:58-68`. **Covered.**
   - `gitrepo/replay_integration_test.go`'s `TestCherryPick` relied on a repository hook and now uses a branch lock. **Covered by the diff.**
2. **`gitrepo.Repo.HooksDir` removed.** Its one caller (`hook.go`), the pin in `cmd/lym/gitrepoboundary_test.go` and the assertion in `gitreads_integration_test.go` are all updated, as is the header of `refscan.go`. **Covered.**
3. **Hook install moved to lym's own directory; chaining, sentinel and the `post-checkout.user` backup dropped.**
   - Updated in the diff: `runners.go`, `fabriccore/add.go`, `export_test.go`, `broadflows_test.go`, the script's own header, and the entries in `cmd/lym/uncontainedwrite_test.go` and `cmd/lym/destructiveguard_test.go`. **Covered.**
   - `tools/sandbox/SANDBOX-FABRIC-SUITE.md:525-545` (F16) is **not covered**. Finding F1.
   - `docs/research/platform/sandboxing-options-2026-10-30.md:67`, `docs/benchmarks/test-redundancy.md:688-693` and the body of the study at lines 207-218 describe the old install. These are dated reports, so I raise nothing on them.
4. **`lymdirs.GitHooksDirName` added.** Its doc comment in `dirs.go`, the line in `lymdirs/doc.go` and the use in `HooksDir` are all in place. **Covered.**
5. **PATTERN entry and background gain a "Repository programs" rule.**
   - PATTERN.md and `pattern/` agree with each other. **Covered.**
   - The rule's wording claims more than the code does. Finding F2.
   - The rule's "(test)" tag has no enforcing test for its "only gitexec" half. Finding F4.
   - This round's directive declares no PATTERN changes, so "Declared PATTERN changes landed" has nothing to check.
6. **Study preamble and README index outcome.** Both are updated. The README's wording claims more than the code does. Finding F2.
7. **Commit messages.** The `Root-Cause:` trailer on 71ad338 names the defect the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer. The `TestCherryPick` change replaces its trigger and keeps its assertions. One commit-message claim is too wide. Finding F3.

**Findings**

- **F1. MEDIUM, consistency.** Location: `tools/sandbox/SANDBOX-FABRIC-SUITE.md:525-545` (F16).
  - The sandbox suite's F16 still tells the tester three things the diff made false:
    - confirm that the operator's hook "was moved to `post-checkout.user`" (line 537);
    - confirm that a plain `git checkout` runs the operator's hook and then fabric's warning (lines 534 and 538);
    - confirm that with `core.hooksPath` set, the hook lands in that directory (line 543).
  - After the diff, the hook installs only in `<state dir>/git-hooks`, nothing chains, and an operator's own `git checkout` never runs lym's hook.
  - Evidence: `SANDBOX-FABRIC-SUITE.md:534-545` against the diff's `internal/fabricengine/hook.go:27-48`.
- **F2. MEDIUM, consistency.** Location: `pattern/PATTERN-gitrepo-client-boundary.md:3` and the PATTERN.md entry, `docs/research/README.md:339-340`, `docs/research/llm-code-run-unconfined.md:9-11`.
  - The rule says every git child "runs no program the repository's config names". The README says lym's git runs "none of the repository's config programs". The study's outcome says lym "overrides each program-running key the repository's config sets".
  - The code overrides only a fixed set of keys. `internal/gitexec/doc.go` itself lists `remote.<name>.uploadpack` and the `ext::` insteadOf rewrite as keys it does not override, and the change description adds `core.alternateRefsCommand` and `core.askPass`.
  - Evidence: the diff's `doc.go` lines 933-934 against `confine.go`'s `programKey`, lines 603-630.
- **F3. LOW, consistency.** Location: commit 71ad338's message, the `runCoreWithin` doc at `internal/gitexec/gitexec.go:269-270`, and the pattern rule's "every git child".
  - Each says every git child "but a `git config` read" or "but a `git config` call" starts confined.
  - The diff's own `listConfig` and the existing `configuredURL` (`remote get-url`) and `probeGitVersion` also start git without the overrides, and so does quarry's raw `gitsrc` spawn via `planglyph.Delta`.
  - None of these runs a repository program today; I checked the quarry forms empirically. The stated exception list is still incomplete.
  - Evidence: `hostgate.go:97-112`, `gitexec.go:214-223`, `repoconfig.go:202-218`, `planglyph/delta.go:21`.
- **F4. LOW, consistency.** Location: `pattern/PATTERN-gitrepo-client-boundary.md`, the "Repository programs" rule marked "(test)".
  - The rule's clause "only `gitexec` builds those overrides" has no enforcing test.
  - `confine_unix_test.go` is a behaviour test of `gitexec.Run`. It does not name the PATTERN entry, unlike the repository's other enforcers of this entry (`cmd/lym/gitrepoboundary_test.go:202`, `gitrepo/gogitcaller_test.go:61`, `fabricengine/remoterefslock_test.go:72`).
  - No scan stops another package from spawning git without the confinement.
  - Evidence: a grep for `PATTERN-gitrepo-client-boundary` across the Go files, and `internal/gitexec/confine_unix_test.go:1-25`.

**Tool calls**

1. A grep for the hook and hooks-directory names across `.go`, `.md`, `.yaml` and `.sh` files, to find readers of the changed hook behaviour outside the manifest.
2. A grep for how "(test)" rules are enforced and for references to the new test, to check the rule's "(test)" tag.
3. A read of the five integration tests that plant hooks, since the first grep surfaced them and the manifest lacked them.
4. A throwaway-repository push, to check whether a local bare origin's `pre-receive` still runs under the override.
5. Removing the throwaway repository, and a grep of `internal/pattern/check_test.go` plus the enforcers that name `PATTERN-gitrepo-client-boundary`, to see how enforcing tests name their entry.

Throwaway repository created and removed: `.scratch/gitcheck-code-affected-set`.
