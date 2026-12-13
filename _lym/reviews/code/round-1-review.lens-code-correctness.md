```yaml
lens: code-correctness
outcome: reported
```

My lens was code-correctness: for each function and branch the diff adds or changes, I ran one concrete input step by step.

**Cases run:**
- **`gitConfigKeys(nil)` and `gitConfigKeys([]string{"set"})`**: both give an empty slice and slicing doesn't panic. Correct.
- **`gitConfigKeys` on `set --file=x $k /srv/target`**: `set` is read as the subcommand, so the key is `$k` and the call counts. Correct.
- **`gitConfigKeys` on `--rename-section old $s`**: returns `[old $s]` and counts. Correct.
- **`gitConfigKeys` on `rename-section old $s`** (subcommand form): returns `[old $s]`. Correct.
- **`gitConfigKeys` on `-- $k v`**: the key is `$k`. Correct.
- **`gitConfigKeys` on `-f $f user.email $e`**: the key is `user.email`, so the call passes. That is correct only when `$f` stays one word (finding 2).
- **`gitConfigKeys` on `--fil x $k /srv/target`**: the key is read as `x`, so the call passes. Wrong (finding 1).
- **`gitConfigKeys` on `-zf x $k /srv/target`**: `x` is read as the key, so the call passes. Wrong (finding 1).
- **`gitConfigKeys` on `--rename-sec foo $s`**: `renames` stays false, so only `foo` is returned and the call passes. Wrong (finding 1).
- **The `config` branch with a single-quoted `'$k'`**: it counts, which over-counts. That is harmless and conservative, so correct.
- **`settingMayRedirectPush("")`**: false. Correct.
- **`settingMayRedirectPush("$k=/srv")`**: true. Correct.
- **`settingMayRedirectPush("user.name=$v")`**: false, since only the value is unresolved. Correct.
- **`settingMayRedirectPush("$kv")`**, no `=`: true. Correct.
- **`settingMayRedirectPush("remote.x=E")`**: true. Correct.
- **`settingMayRedirectPush("`cat")`**, a backquote word as split: true. Correct.
- **`isUnexpandedShellWord`** with a word holding `$`, one holding a backquote, and a plain word: true, true, false. Correct.
- **`--config-env=$k=E` and `--config-env $k=E`** in `parseGitInvocation`: both set `redirectsPush`. Correct.
- **`-c $k=/srv/target`** as a global option: sets `redirectsPush`. Correct.
- **The `clone` branch with `--config=$k=/srv/target`, `-c $k=x` and `-c$k=x`**: all count. Correct.
- **The `clone` branch with `--conf=$k=x`**: missed, because `cloneConfigValues` matches only `--config=` (finding 1). The literal-key form of this gap was already there before the diff.

**Findings:**

1. **MEDIUM · design · `internal/burlerengine/cluster.go:634` (`gitConfigKeys`, `gitConfigValuedOptions` at :113, `renames` at :636)**
   `gitConfigKeys` places the key by exact option spellings only. Git also accepts abbreviated long options and bundled short options, which shifts the key word, so an unresolved key goes uninspected and the call passes.
   - Checked with git 2.53.0: `git config --fil x user.name v1` wrote to file `x`, so `--fil` is read as `--file`.
   - `-zf x --list` read file `x`, so `-zf` bundles the valued `-f` with `-z`.
   - `--rename-sec user person` was accepted as `--rename-section` (it failed only with `fatal: no such section: user`).
   - So `git -C /tmp/r config --fil x $k /srv/target`, `config -zf x $k /srv/target` and `config --rename-sec foo $s` all pass the check, and a later push to a created repository is let through.
   - Clone has the same method gap: `cloneConfigValues` at :649 misses `--conf=$k=x`.
   - The fix needs one of two approaches: match option prefixes the way git does (including clusters whose last letter takes a value), or count any `$` word among the config args that come before or at the key position, option values included.

2. **MEDIUM · design · `internal/burlerengine/cluster.go:635` (`gitOperands` skipping valued-option values), `shellwords.go:147` (`expand` leaving an unknown `$f` as one word)**
   An unquoted, unresolved option value can split into several words and carry the key with it, but `gitConfigKeys` skips it as an option value.
   - Checked: with `f="y user.email"`, `git config -f $f v2` wrote `email = v2` to file `y`. The key came from inside `$f`'s value.
   - So `f` set in another command, then `git -C /tmp/r config -f $f /srv/target`, passes. `-f` swallows `$f` and the key is read as `/srv/target`, which has no `$`.
   - If `$f` is `.git/config remote.o.url`, that call sets `remote.o.url` in the repository's own config, and the next push passes.
   - The same applies to `--file=$f`, `--type $t`, `--default $d`, `--comment $c` and the other valued options.
   - The test row "push after a config value held in a variable" (`cluster_test.go:732`, `config -f $f user.email $e`, expected to pass) pins this shape as passing.
   - Fix: count a call whose valued-option value, before the key, holds an unexpanded `$` or backquote.

No error paths: these are pure functions. I created `.scratch/gitcheck-code-correctness` and removed it.

Tool calls:
1. Ran git config in that throwaway repository to check abbreviation, `-zf` bundling, split `-f` values and `--rename-sec`. My context had no evidence of how git parses these.
2. Removed `.scratch/gitcheck-code-correctness` by its literal path.
