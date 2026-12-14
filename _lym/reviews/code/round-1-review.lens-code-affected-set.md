```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc, stencil and rule that reads it.

**Per change, the set found and whether it is covered**

1. **`describeGitDirectory` gains the `repositoryApart` case, and the `!dirKnown` text narrows to "after a bare cd or cd -"** (`internal/burlerengine/cluster.go:271-277`).
   - Caller `runsMutatingGit` (`cluster.go:256`) and its consumer `forkViolation` (`cluster.go:853-856`): covered.
   - New test row (`cluster_test.go:326-339`): covered.
   - No test asserted the old "after --git-dir, --work-tree, a bare cd or cd -" text, so none was left stale. The bare-cd rows (`cluster_test.go:635-636`) check only the counted command.
   - `doc.go:270-272` and `doc.go:292-294`: covered.
   - The rule constant `rulePushAfterUnknownRemoteChange` (`cluster.go:115`) and `doc.go:308` still call a `git remote` change under `--git-dir` or `--work-tree` "a directory the audit cannot resolve". The diff now keeps that wording for a bare cd or cd - alone. **Not covered: finding 1.**
   - The push rules (`pushMutates`, `cluster.go:359-397`) also reach a `--git-dir` or `--work-tree` call, and their errors name neither the option nor `git -C`. **Not covered: finding 2.**
2. **New field `gitInvocation.repositoryApart`, set in `parseGitInvocation`** (`cluster.go:616-617`, `cluster.go:636`).
   - Its only reader is `describeGitDirectory`: covered.
   - The `parseGitInvocation` doc comment (`cluster.go:623-624`) mentions only `dirKnown` being cleared. The field's own comment covers the rest, so this is no finding.
3. **New sentence in `burler-cluster-fan.md:22` and `burler-fix-self-check.md:68-70`.**
   - The two prompts carry the same text and agree with each other, with the push clause that names `git remote` changes under `--git-dir` or `--work-tree`, and with the code, which counts every mutating subcommand under those options.
   - The stencils are read through `contracts/stencils/stencils.go` and `internal/burlerengine/prompt.go`. `prompt_test.go`, `markers_test.go` and `template_test.go` carry no assertion on the boilerplate text: covered.
   - No other repository copy of the boilerplate exists (grep for "pick a name no later word uses" found only these two files): covered.
   - Stencil wording: the sentence drops and weakens no existing rule: covered.
4. **Rationale comments** (`cluster.go:165-166`, `doc.go:293-294`).
   - Both agree with the stencils.
   - No doc under `docs/` or `pattern/` and no `PATTERN.md` entry describes this audit, so nothing was left stale.
5. **Repository rules, PATTERN declarations and the commit.**
   - `PATTERN-file-length`: `cluster.go` is 930 lines, under 1000: covered.
   - `PATTERN-test-speed`: one row added to the existing table test, no new top-level test: covered.
   - Declared PATTERN changes: the directive declares none, so nothing is due.
   - Commit: no `Pattern-Departure:` is needed. The `Root-Cause:` trailer names the wording and prompt gap the diff touches: covered.

**Findings**

1. MEDIUM, consistency.
   - Location: `internal/burlerengine/cluster.go:115`, `rulePushAfterUnknownRemoteChange`, and `internal/burlerengine/doc.go:308`.
   - Summary: a `git remote` change under `--git-dir` or `--work-tree` makes every later push count under a rule that calls its directory one "the audit cannot resolve". The diff's `describeGitDirectory` split now keeps that phrase for a bare cd or cd - alone, so this error names neither the repository option nor `git -C`.
   - Evidence: `recordRemote` sends every call with `dirKnown` false to this rule (`cluster.go:446-447`); `parseGitInvocation` clears `dirKnown` for the repository options (`cluster.go:636`); the narrowed wording is at `cluster.go:277`.
2. MEDIUM, design.
   - Location: `internal/burlerengine/cluster.go:359-397`, `pushMutates`.
   - Summary: a push under `--git-dir` or `--work-tree` from a fork-made repository gets `from == ""`. It is then counted under `rulePushToRemoteOutside` ("a remote the fork did not point into a repository it created"), even when the fork did point it, or under `rulePushToPathOutside` or `rulePushSetsUpstreamOutside`.
   - The error carries no directory text and so never names the option or `git -C`. The decision record asks for the allowed form in "the audit's error", and the new wording reaches only `ruleOutsideCreated`.
   - Evidence: `cluster.go:255-257` describes the directory only for `ruleOutsideCreated`; `cluster.go:360` and `cluster.go:378` show the empty repository key; `decision-record.md:26-28`.

No throwaway repository was created.

Tool calls:
- grep for the old and new wording, and for the Go files that load the two stencils: to find readers my context lacked.
- grep of the tests for bare-cd assertions and boilerplate checks, and of docs, `pattern/` and `PATTERN.md` for fork-audit text: to check stale assertions and docs my context lacked.
