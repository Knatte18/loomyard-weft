# Count an unresolved config key as a push redirect in the fork audit

The fork audit in `internal/burlerengine` refuses a fork's push once a config key that may redirect pushes has been named.
It matched literal key prefixes only (`remote.`, `url.`, `branch.`, `include.`, `includeif.`).
A key the audit could not expand therefore passed.
That covers a variable set in another command or from a command substitution, as in `git config $k /srv/target` followed by `git push`.
A later push into a created repository was then let through even though `$k` may have been `remote.o.url`.

## What changes

- `git config` now counts as naming a push-redirect key when its key word still holds a `$` or a backquote after same-command variable expansion.
  The new `gitConfigKeys` finds the key word: the first operand after git config's valued options, after a subcommand such as `set` when one is given, and both section names of a `rename-section`.
  A value word holding an unexpanded variable, as in `git config user.email $e`, still passes.
- The same holds for a key given with `-c`, `--config-env` or a git clone `-c`/`--config`, through the new `settingMayRedirectPush`, which reads the key before the first `=`.
- A key held in a variable the command itself set was already expanded before the check, and now has a test row.

## Design decisions

- Any key the audit cannot resolve counts, reads such as `git config --get $k` included.
  The literal check already counts a read of a redirect key, so this keeps one rule; a fork has no need to read a config key through an unknown variable.
- The fix covers `-c`, `--config-env` and clone `--config` as well as `git config`, since an unresolved key there leaves the same gap.

## Tests

`TestMutatingGitCommands` in `internal/burlerengine/cluster_test.go` gains rows for a key from a variable set in another command, from a command substitution with `config set --file=`, a `--rename-section` target, a `-c` key, a clone `--config` key, a key the command set itself, and a value (not a key) held in a variable, which still passes.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
