# Count an unresolved config key as a push redirect in the fork audit

The burler fork audit lets a fork push into a repository it created,
unless an earlier command may have redirected the push through a `remote.`, `url.`, `branch.`, `include.`
or `includeif.` config key.
It compared only literal key prefixes,
so `git config $k /srv/target` followed by a push passed when `$k` was set in another command or from `$(...)`.

The audit now refuses the later push when text it cannot resolve may name such a key:

- A key that still holds a `$` or a backquote after same-command variable expansion counts,
  whether given to `git config`, `-c`, `--config-env` or `git clone -c`/`--config`.
- Unexpanded text that the shell may split into more words counts
  when it stands in a `git config` option or option value, in a word before git's subcommand, or in a clone setting.
  With `$f` or `$x` unknown, a push after `git config -f $f /srv/target` is refused,
  as is `git -C $x push ...` itself.

The violation message and both burler fork stencils state the widened rule.

## Design decisions

- An unresolved value after a `git config` key (`git config user.email $e`) still passes.
  An unquoted one in a `-c` or clone setting (`git -c user.name=$x push`) counts, since the shell may split it.
- A double-quoted option value (`git -C "$x" log`) passes, since the shell keeps it as one word.
  A quoted list such as `"$@"` and any backquote count as splitting.
- A single-quoted or escaped `$` in a key counts too.
  The over-count only refuses more.
- `git config` options are read the way git's parser accepts them:
  any prefix of a long option, and `-f`/`-t` inside a short-option cluster.
  Clone's `-c` and `--config` are read the same way.
- The config-key reading moves from `cluster.go` to a new `internal/burlerengine/gitconfig.go`.

## Known gap, unchanged here

`gitOperands` still matches `git clone` options by exact spelling.
From reading the code, `git clone -qc a=b /srv/target /tmp/w` or `--conf a=b` would take `a=b` as the source
and record `/srv/target` as a repository the fork created, so a later commit there would pass the audit.

## To check by hand

- A `git config` option spelling (abbreviated long option, short-option cluster, clone's `--config` prefix)
  must not move an unresolved key out of the inspected position:
  `readGitConfigArgs` and `cloneConfigValues` in `internal/burlerengine/gitconfig.go`.
- A `git config` option value that the shell splits must not carry a key past the check:
  the `config` case of `gitInvocationMutates` in `internal/burlerengine/cluster.go`,
  and `splits` from `shellVariables.expand` in `internal/burlerengine/shellwords.go`.

## Merge danger

**Door:** two-way
**Blast radius:** burler
