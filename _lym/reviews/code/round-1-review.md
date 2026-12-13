---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go#shellVariables.apply
    summary: An assignment the shell skips or confines (after && or ||, in a pipeline, in the background, in a glued subshell, inside $(...) or a loop body) still sets the variable in the audit, so a git write outside every created repository passes.
    fix: "In internal/burlerengine/shellwords.go, make splitShellSegments record for each segment the operator that opened it (start, ;, newline, &&, ||, |, &) and the one that closed it, and whether it lies inside an unbalanced ( or $( or after a compound keyword (for, while, until, if, case, {, a word opening with ( or a function definition) earlier in the command. In shellVariables.apply, set a variable from a NAME=value segment only when that segment was opened by the start, ; or a newline, was closed by ;, a newline, &&, || or the end, and lies at depth zero outside every compound; otherwise delete each name it assigns. Add rows to TestFirstMutatingGitCommandScopesToForkRepositories in internal/burlerengine/cluster_test.go that must still count: `d=/srv/target; git init /tmp/r; true || d=/tmp/r; git -C $d commit -m x`, `d=/srv/target; git init /tmp/r; d=/tmp/r | true; git -C $d commit -m x`, `d=/tmp/r; git init $d; (d=/srv/target; git -C $d commit -m x)`, and `git init /tmp/r; v=$(:; d=/tmp/r; :); git -C $d commit -m x`, each expecting the whole command. Both reported commands stay passing, since each of their assignments opens after ; or at the start. Rewrite the design note in _lym/landing/summary.md that accepts `a && d=x || d=y`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go#shellVariables.expand
    summary: An unquoted expansion of a known value is kept as one word, though the shell splits it at whitespace and globs it, so `d='/tmp/r/x -C /srv/target'` makes `git -C $d commit` pass while git commits in /srv/target.
    fix: "In internal/burlerengine/shellwords.go, record per expansion offset in shellWord whether its $ stood inside double quotes (splitShellSegments knows this at the quote == '\"' branch). In shellVariables.expand, for an unquoted expansion whose known value holds a space, tab, newline, *, ? or [, write the reference back unexpanded, as for an unknown variable, so the directory matches no created repository. Add a row to TestFirstMutatingGitCommandScopesToForkRepositories in internal/burlerengine/cluster_test.go: `d='/tmp/r/x -C /srv/target'; git init /tmp/r; git -C $d commit -m x`, expecting the whole command, and keep the quoted form `git -C \"$d\"` expanding."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/burlerengine/cluster.go#forkRepositories.rootOf
    summary: "A path that keeps an unexpanded $ still matches a created repository, against the diff's own doc: `d=/tmp/r; git init $d; e=$(cat f); git -C $d/$e commit` passes though $e may climb out, and a repository recorded under a literal `$d` matches a later `$d` after the shell changed it."
    fix: "In internal/burlerengine/cluster.go, make rootOf report no repository when invocation.dir holds a $, make record refuse a resolved path that holds a $, and make leadsInto and sourceLeadsIn report false for a resolved path that holds a $. The directory stays known, so describeGitDirectory still names it through its $ branch. This makes cluster.go's doc line \"A variable set any other way stays as written, so its directory matches no created repository\" and doc.go's \"A variable set any other way is unresolvable\" true. Change the row \"relative -C under an anchored cd\" in internal/burlerengine/cluster_test.go:600 to expect its whole command, and add a row `d=/tmp/r; git init $d; e=$(cat f); git -C $d/$e commit -m x` expecting the whole command."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/burlerengine/shellwords.go#shellVariables.apply
    summary: "The forget rule matches only a bare NAME or a NAME= prefix, so `d+=/../../srv/target`, `d[0]=/srv/target`, `printf -vd ...`, `eval \"x=1 d=/srv/target\"` and `source f` change $d in the shell while the audit keeps its old value."
    fix: "In shellVariables.apply in internal/burlerengine/shellwords.go, in the non-assignment branch also delete the name before a += or a [ in a word, the name attached to a -v option word, and every NAME= occurrence anywhere inside a word's text (which covers eval strings), and clear every variable when the segment's first word is source or a lone dot. Add one row to TestFirstMutatingGitCommandScopesToForkRepositories in internal/burlerengine/cluster_test.go: `git init /tmp/r; d=/tmp/r; d+=/../../srv/target; git -C $d commit -m x`, expecting the whole command."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/burler/burler-fix-self-check.md:22
    summary: "The fork rule and the docs say a plain NAME=value variable resolves, but the audit also forgets it once a later segment names it as a bare word or in a NAME= word, so a fork that follows the prompt, as in `git -C $d commit -m d; git -C $d tag v1`, is still counted."
    fix: "Add to the new sentence in contracts/stencils/burler/burler-fix-self-check.md:22-26 and the matching sentence in the boilerplate of contracts/stencils/burler/burler-cluster-fan.md:10, identically in both, that a later word of the command that is the variable's name alone or starts with NAME= forgets it, so pick a name no later word uses. State the same in the doc line at internal/burlerengine/doc.go:336 and in mutatingGitCommands' doc at internal/burlerengine/cluster.go:160."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#describeGitDirectory
    summary: "The error names a path the fork never wrote, or a wrong reason: an anchored path climbing above its anchor prints the internal ../ marker (`../$S/../target`, or `../~/r/../..` called relative to the starting directory), and a single-quoted '$d' is called a path through a shell variable."
    fix: "In describeGitDirectory in internal/burlerengine/cluster.go, add a branch ahead of the $ and relative branches for a dir that starts with ../ followed by ~ or $ (the marker resolveShellPath in internal/burlerengine/shellwords.go returns for an anchored path climbing above its anchor) that prints the path without the leading ../ and says it climbs above its ~ or $ anchor, which the audit cannot place. For the $ branch, word the reason as a path holding a $ the audit did not expand, which stays true for a single-quoted $."
---

The diff does what the board entry asks for.
Both reported commands pass, as the two new rows in `TestFirstMutatingGitCommandScopesToForkRepositories` show with their elided tails filled in.
The error names the directory.
Both stencils carry the same rule.
The move to `shellwords.go` changes nothing beyond `shellWord` and the reset of its new fields, and `cluster.go` at 916 lines leaves the ratchet as PATTERN-file-length requires.
The findings below are all one kind of gap: the audit now resolves variables, so its model of a variable can differ from the shell's.
Before the diff, every such case counted because `$d` matched nothing.
Some of them passed even then, when the repository was recorded under the same literal `$d`.
None blocks: each needs a command shape a fork following the new prompt rule has no reason to write.

### [MEDIUM] Skipped or confined assignments still set the variable

**Location:** `internal/burlerengine/shellwords.go#shellVariables.apply`

**Issue:** `splitShellSegments` splits at `;`, `&`, `|` and newlines alike, and `apply` sets a variable from every `NAME=value` segment.
In bash, an assignment after a failed `&&` or a succeeding `||` never runs.
One in a pipeline, in the background or in `$(...)` runs in a subshell.
In `(d=/srv/target; git -C $d commit)`, the word `(d=/srv/target` fails `isShellName`, and the forget step deletes the name `(d`, so the audit expands `$d` to the earlier `/tmp/r`.
The change description accepts the `&&`/`||` case by analogy with `cd`, but no ruling settles it, and the pipeline, background, subshell and loop cases go further.

### [MEDIUM] Unquoted expansion is never field-split

**Location:** `internal/burlerengine/shellwords.go#shellVariables.expand`

**Issue:** `expand` puts a known value in place as one word whether or not the `$` was quoted.
The shell splits an unquoted value at whitespace, so `-C $d` with `d='/tmp/r/x -C /srv/target'` becomes two `-C` options.
The audit resolves one directory under `/tmp/r`.

### [MEDIUM] A path with an unexpanded $ still matches a created repository

**Location:** `internal/burlerengine/cluster.go#forkRepositories.rootOf`

**Issue:** The diff's doc comment on `mutatingGitCommands` says a variable set any other way stays as written, so its directory matches no created repository.
`doc.go` adds that such a variable is unresolvable and that an unresolvable directory never passes.
The code does not keep either claim.
`resolveShellPath` treats a leading `$NAME` as an anchor.
So `git init $x/r` followed by `git -C $x/r commit` matches literally, whatever happened to `$x` in between.
`$d/$e`, with `$d` known and `$e` unknown, lies lexically inside `$d`'s repository even when `$e` holds `..`.

### [LOW] The forget rule misses in-place and indirect assignments

**Location:** `internal/burlerengine/shellwords.go#shellVariables.apply`

**Issue:** The non-assignment branch takes `strings.Cut(word.text, "=")` and deletes that name.
It misses these forms:
- `d+=...`, where the name is `d+`;
- `d[0]=...`, which bash applies to `$d`;
- `printf -vd`;
- an `eval` string with more than one assignment;
- a sourced file.

These are the "builtins that take a name as an operand" and "eval or source" forms the focus directive asks about.

### [LOW] Docs and stencils omit that a bare mention forgets a variable

**Location:** `contracts/stencils/burler/burler-fix-self-check.md:22`

**Issue:** `apply` deletes every name a non-assignment segment holds as a bare word or a `NAME=` prefix.
Only the change description says so.
A fork can follow the new prompt rule exactly and still halt the run, which is the failure the task set out to stop.

### [LOW] The error misnames climbing and single-quoted directories

**Location:** `internal/burlerengine/cluster.go#describeGitDirectory`

**Issue:** For an anchored path that climbs above its anchor, `resolveShellPath` returns `"../" + p` as a marker for a path that lies inside no root.
`describeGitDirectory` prints that marker as though it were the path.
For `~` it then calls the path relative to the starting directory.
A single-quoted `'$d'` is a literal directory, yet the message calls it a path through a shell variable.

## Rejected

- code-scope reported no findings, so it has nothing to reject.
- The correctness lens said that before the diff every case in its first finding counted. That does not hold for the glued-subshell case when the repository was made with `git init $d`, since the literal `$d` matched then too. The finding stands, with that case covered by F3.
