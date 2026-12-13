```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix commit's code, traced by reading only (nothing run).

**1. BLOCKING: an assignment in a backgrounded `&&`/`||` list still sets the variable.**
- **Changed text:** `splitShellSegments` in `shellwords.go`, the `persists := … (sequences(closer) || closer == "&&" || closer == "||")` line, and the matching "before … a && or a ||" wording in `cluster.go`, `doc.go` and both stencils.
- **What is wrong:** `&` backgrounds the whole and-or list, so `d=x && true &` assigns `d` only in a subshell.
- **Case:** `d=/srv/target; git init /tmp/r; d=/tmp/r && true & git -C $d commit -m x`.
  - The `d=/tmp/r` segment opens after `;` and closes with `&&`, so the audit sets `d=/tmp/r` and passes the commit.
  - Bash commits in `/srv/target`.
- **Why it matters:** F1's "in the background" premise is left unresolved.
- **Possible fix:** when a `&` closes a list, forget what the segments of that and-or list set, or mark them non-persisting retroactively.

**2. LOW: `eval` and `source` are missed behind `if`, `while`, `until` or a prefix assignment.**
- **Changed text:** `runsUnseenShellCode` and `shellCommandPrefixes` in `shellwords.go`, and the `apply` doc "A segment that runs eval or a sourced file forgets every variable".
- **What is wrong:** `words[0]` is `if` or `X=1`, so nothing is cleared.
- **Cases:**
  - `d=/tmp/r; git init $d; if source ./f; then :; fi; git -C $d commit -m x` keeps `d`.
  - `x=1 eval "y=1 d=/srv/target"` also keeps `d`: the eval string is one word, and only its leading name `y` is forgotten.

**3. LOW: parenthesis depth can go negative and then hide a real subshell.**
- **Changed text:** `nested = depth > 0 || backquoted`.
- **What is wrong:** `"$(echo ")")"` leaves an unmatched unquoted `)` under this lexer, so `depth` is -1. A later `(:; d=/tmp/r; :)` then reads as depth 0, and the inner assignment persists.
- **Possible fix:** test `depth != 0`.

**4. LOW: an unquoted empty value is not removed as a word.**
- **Changed text:** the `case known && (expansion.quoted || !strings.ContainsAny(value, " \t\n*?["))` branch in `expand`.
- **What is wrong:** the shell drops an unquoted empty expansion, while the audit keeps it as an empty word.
- **Case:** `e=; git -C $e /srv/target commit -m x`.
  - The shell runs `git -C /srv/target commit`.
  - The audit reads `/srv/target` as the subcommand and passes it.
- **Possible fix:** leave the reference unexpanded when an unquoted value is empty.

No caller is broken: the one caller of `splitShellSegments` and `apply` in `cluster.go` matches the new signatures. The new rows were seen failing against the old code in the parent's gate run.

Tool calls: none. No throwaway repositories created.
