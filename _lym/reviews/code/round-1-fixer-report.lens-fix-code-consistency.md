```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the change set for F1–F6 agrees with its siblings, docs and search sets (consistency lens).

Finding sets left unchecked: none.

**LOW** — `rulePushAfterRedirectKey` and the `pushRedirect` field comment, both unchanged in `internal/burlerengine/cluster.go`
- **Summary:** both still say the rule is triggered by a git config key, but the fix now also triggers it with no key named.
- **Evidence:** `cluster.go:114` reads "a push under or after a git config key that may redirect it". The field comment near `cluster.go:213` reads "by naming a config key, changing a remote or making a link".
- **Effect:** `parseGitInvocation` now sets `redirectsPush` for any unresolved word before the subcommand. So `git -C $x push …`, or a push after `git -C "$S" log`, is refused with a message naming a config key that no command holds. The same happens with an unresolved `git config` option value.

No other disagreement in the change set:
- A search for the old names (`gitConfigKeys`, `gitConfigValuedOptions`, `TestMutatingGitCommands`) found nothing.
- A search for the redirect rule found it stated only in the two stencils, `doc.go` and `cluster.go`; the stencils and `doc.go` were updated.

Outside this lens, and not made worse by the fix: `gitOperands` still matches `git clone` options by exact spelling. With `git clone -qc a=b /srv/target /tmp/w`, `recordClone` would take `a=b` as the source and record `/srv/target` as a repository the fork created.

No throwaway repositories created.

Tool calls (3):
- `git grep` for `includeif.` and redirect wording: finds every site that states the rule, which my context did not show repo-wide.
- `git grep` for the old symbol and test names: my context had no repo-wide search for stale references.
- `sed -n 690,800p cluster.go` plus `git grep "fork audit"` in `*.md`: looked for violation wording and other audit docs. The source range held nothing relevant.
