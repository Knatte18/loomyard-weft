```yaml
lens: code-affected-set
outcome: reported
```

The lens checks what the change forces outside the lines the diff touches: callers, tests, docs, stencils, rule documents and commit trailers.

**Per change, the set found:**

1. **`readGitConfigArgs` returns a third result, `namesSections`.**
   - Its only caller is `gitInvocationMutates` (`internal/burlerengine/cluster.go:327`), which the diff updates. Covered.
   - No test calls `readGitConfigArgs` directly; it is reached through `TestFirstMutatingGitCommandScopesToForkRepositories`. Covered.
2. **New `keyMayRedirectPush` and `gitPushNeutralKeyVariables`; `settingMayRedirectPush` now calls `keyMayRedirectPush`.**
   - Callers of `settingMayRedirectPush` are the `-c` and `--config-env` parsing at `cluster.go:679` and `cluster.go:683`, and the clone settings at `cluster.go:338`. All pick up the new behaviour. Covered.
   - Existing rows for `-c remote.pushDefault=x` (`cluster_test.go:745`), `--config-env=remote.origin.pushurl` (`cluster_test.go:763`) and `clone -c remote.origin.pushurl` (`cluster_test.go:789`) still name keys that count. Covered, still correct.
3. **The doc text of the audit rule.**
   - `doc.go:319-324` and the `mutatingGitCommands` doc at `cluster.go:199-204` both gain the same two lines. They agree. Covered.
4. **The rule message `rulePushAfterRedirectKey`** (`cluster.go:121`) is unchanged. Its wording ("a git config key ... that may redirect it") still holds, since only keys that may redirect count. Covered.
5. **Stencils that state the same key rule to agents.**
   - `contracts/stencils/burler/burler-cluster-fan.md:23` (fork boilerplate) and `contracts/stencils/burler/burler-fix-self-check.md:53` still say every push breaks the rule after any `git config` key starting `remote.` or `branch.`.
   - The audit now lets `remote.<name>.fetch`, `remote.<name>.push` and `branch.<name>.remote`, `pushremote` and `merge` pass. The stencils were not updated, so they are stricter than the audit. Not covered (finding 1).
6. **Repository rules.**
   - PATTERN-file-length: `cluster.go` is 968 lines and `gitconfig.go` is 164, both under 1000. Holds.
   - No PATTERN entry is declared changed. The diff does not touch `PATTERN.md` or `pattern/`. Nothing to land.
7. **Commit trailers.**
   - `Root-Cause:` names the prefix-only key match, and the diff removes it. Holds.
   - There is no `Pattern-Departure:` trailer, and none is needed.
   - The `Loosened-Check:` trailer belongs to the rubric's "Loosened checks" bullet, which is outside this lens.

**Findings:**

1. **LOW, consistency** — `contracts/stencils/burler/burler-cluster-fan.md:23` and `contracts/stencils/burler/burler-fix-self-check.md:53`.
   - The fork and fixer-check stencils still tell agents that every push breaks the rule after any config key starting `remote.` or `branch.`. The audit now treats a remote's fetch or push key and a branch's remote, pushremote or merge key as push-neutral.
   - Evidence: the stencil text at those lines, against `gitPushNeutralKeyVariables` and `keyMayRedirectPush` at `internal/burlerengine/gitconfig.go:19-22` and `gitconfig.go:60-66`.
   - The stricter text is safe: a fork that follows it never trips the audit. But the agent-facing statement of the rule no longer matches the rule the audit enforces, and the decision record does not ask for the stencil to change.
   - Possible fix, if the handler keeps this finding: add the neutral-key exception to both stencils, or record that the stricter fork rule is intended.

**Tool calls:**
1. Grep for `includeif` across the repository's `.md` and `.go` files and the `_bolt` specs, plus the `rulePushAfterRedirectKey` definition. My context lacked the docs and stencils outside `burlerengine` that state the key rule, and the rule message text.
2. Grep of the two stencils' `includeif` lines and of `PATTERN.md` for burler entries, to get the exact stencil lines and any PATTERN entry for the audit.
3. `wc -l` on `cluster.go` and `gitconfig.go`, plus the context of `burler-fix-self-check.md` lines 45-60. This checks PATTERN-file-length, and shows the stencil's wording around the key rule.

I created no throwaway repository.
