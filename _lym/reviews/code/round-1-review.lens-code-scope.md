```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the goal points of the decision record.

**Decisions.** The record holds only the board entry under `## Goal`, with no `Added after Discussion` entries (`_lym/discussion/decision-record.md:1-27`). Its Idea paragraph sets two goal points:
- **G1:** expand the key through the same-command variable resolution (`shellVariables.expand`).
- **G2:** treat a git config whose key stays unresolved as naming a push-redirect key, so the check refuses rather than passes.

**Per change**
- **C1. Unresolved `git config` key counts as a redirect.** This covers `gitConfigValuedOptions`, `gitConfigSubcommands`, `gitConfigKeys`, `isUnexpandedShellWord` and the `config` case (`cluster.go:111-120`, `cluster.go:310`, `cluster.go:627-645`). Traces to G2.
- **C2. Unresolved `-c` / `--config-env` / clone `-c`/`--config` key counts as a redirect.** This covers `settingMayRedirectPush` and its three call sites (`cluster.go:312`, `cluster.go:619-625`, `cluster.go:698`, `cluster.go:702`). Traces to G2.
  - The board entry's Seen paragraph names the gap as "A config key held in a variable the audit has not expanded".
  - A `-c` or clone `--config` key is such a config key, and the existing audit already treats them as one route: the doc comment at `cluster.go:197` reads "It is named by git config, -c, --config-env, or a git clone -c or --config."
  - So this is the same rule applied across that route, not new scope.
  - For a literal key the clone branch behaves as before, since `namesPushRedirectKey` is a prefix match on the whole `key=value` word.
- **C3. Doc comment on `mutatingGitCommands`** (`cluster.go:198`) **and the package doc sentence** (`doc.go:298`). Forced by C1 and C2: the documented behaviour changed.
- **C4. Test rows in `TestFirstMutatingGitCommandScopesToForkRepositories`** (`cluster_test.go:701-735`). Forced by C1 and C2. The row "push after a config key held in a variable the command set" pins G1.

**Per decision**
- **G1** is built with no new code. `runsMutatingGit` already expands each segment's words through `variables.apply`, which calls `expand`, before `parseGitInvocation` sees them (`cluster.go:246`, `shellwords.go:64`). So the key reaches C1's check already expanded. The C4 row pins this.
- **G2** is built by C1, with C2 carrying it to the other config-key routes. C3 and C4 follow from both.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built.

Out of scope for this lens: the summary names the test function `TestMutatingGitCommands`, which does not exist. The rows are in `TestFirstMutatingGitCommandScopesToForkRepositories` (`cluster_test.go:578`).

Tool calls: none. Throwaway repositories created: none.
