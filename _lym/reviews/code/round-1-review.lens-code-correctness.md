```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function the diff adds or changes on concrete inputs and checked the results against bash and git.

**List: each function or branch, the case run, and whether it is correct**
- `splitShellSegments`, `$` offsets: inputs `$d`, `"${d}/sub"`, `'$d'`, `\$d` and `"\$d"`. Correct: only the unquoted and double-quoted `$` are recorded.
- `splitShellSegments`, `plainPrefix`: inputs `d="/x"`, `"d"=x` and `d\=x`. Correct: only the first is an assignment.
- `isAssignmentSegment`: an empty segment, `d=/x e=$d`, and `set -u`. Correct.
- `shellVariables.expand`: `${d:-$e}`, `$dx` with only `d` known, `$1`, `$((d=1))` and `` `x` ``. Correct on its own terms.
- `shellVariables.apply`, assignment branch: `B=/wt/x; W=$B/wt` chains correctly. `d=$(pwd)` forgets `d`. Correct.
- `shellVariables.apply`, forget branch: `read d`, `export d=/s`, `for d in …`, `then d=/s` and `( d=/s )` all forget `d`. Correct. `(d=/s` and an assignment run in a pipeline, in the background, after `&&` or `||`, inside `$(…)` or inside a loop body are wrong (finding 1).
- `expand`'s consumers (`-C`, `cd`, the subcommand word, push and remote operands): wrong for an unquoted value that holds a space or a glob (finding 2). An empty value is counted, which is correct.
- `runsMutatingGit` with a struct result: `git commit -am x && git init /tmp/r && git -C /tmp/r push` gives rule `ruleOutsideCreated` and directory "the command's starting directory". Correct.
- `describeGitDirectory`, unknown-directory branch: after `--git-dir`, `cd` and `cd -`. Correct.
- `describeGitDirectory`, `.` branch: `git commit`. Correct.
- `describeGitDirectory`, `$` branch: `$R` is correct. `"$S/../target"` prints a path the fork never wrote (finding 3).
- `describeGitDirectory`, relative branch: `.scratch/x` is correct. `~/r/../..` is misreported as relative (finding 3).
- `describeGitDirectory`, anchored branch: `/tmp/other`. Correct.
- `forkViolation`: the directory suffix appears only for `ruleOutsideCreated` and is added before the em dash. Correct.
- `pushFrom` way forward: the expanded `/wt/.scratch/exp2/r`. Correct.

**Findings**

1. MEDIUM, design. `internal/burlerengine/shellwords.go:376-399` (`shellVariables.apply`, called from `cluster.go:227`).
   The audit applies an assignment the shell never makes in the current shell, so a git write outside every created repository passes.
   - The method sets a variable from every `NAME=value` segment, wherever that segment runs.
   - Bash checked here: `d=/a; d=/b | true` leaves `/a`, `false && d=/b` leaves `/a`, and `(d=/b; …)` leaves `/a` outside the subshell.
   - Pipeline example: `git init /tmp/r; d=/tmp/r | true; git -C "$d" commit -m x` passes the audit as `/tmp/r`. The shell runs `git -C "" commit`, and git docs say an empty `-C` leaves the current directory unchanged, so the commit lands in the starting directory.
   - The same happens after `false &&`, with `d=/tmp/r &`, and inside `v=$(:; d=/tmp/r; :)`.
   - Loop body: in `do :; git -C $d commit; d=/srv/target; done`, the second pass writes to `/srv/target`.
   - Glued subshell: `d=/tmp/r; git init $d; (d=/srv/target; git -C $d commit)`. The word `(d=/srv/target` fails `isShellName`, and the forget loop deletes the name `(d`, so `d` keeps `/tmp/r` in the audit while the subshell commits in `/srv/target`.
   - Function bodies and `source` run later or set variables unseen, with the same effect.
   - Before the diff, every one of these counted, because `$d` matched nothing.
   - The change description's design note accepts only `&&`/`||`, by analogy with `cd`. It does not cover pipelines, `&`, subshells, `$(…)` or loops, and `doc.go:333` together with `cluster.go:159-160` claims more than the code does.
   - Evidence: `shellwords.go:378-398`, bash output above, `git help git` on `-C ""`.

2. MEDIUM, design. `internal/burlerengine/shellwords.go:404-427` (`expand`).
   An unquoted expansion stays one word with no field splitting or globbing.
   - `d='/tmp/r -C /srv/target'; git init "$d"; git -C $d commit -m x`: the audit records root `/tmp/r -C /srv/target`, so `-C $d` passes.
   - Bash splits it to `git -C /tmp/r -C /srv/target commit` (checked above), which commits in `/srv/target`.
   - An unquoted value holding a glob character has the same gap.
   - Before the diff this counted.
   - `shellWord` records no quoted or unquoted flag per expansion, so the audit cannot tell the two cases apart.
   - Evidence: `shellwords.go:357-365`, `shellwords.go:417-419`, the `printf` output above.

3. LOW, design. `internal/burlerengine/cluster.go:261-273` (`describeGitDirectory`).
   The error names a wrong directory, or a wrong reason, for an anchored path that climbs above its anchor.
   - `resolveShellPath` returns the internal marker `../` + p for such a path (`shellwords.go:606-607`).
   - `git -C "$S/../target"` prints `../$S/../target, a path through a shell variable…`, a path the fork never wrote.
   - `git -C ~/r/../..` prints `../~/r/../.., relative to the command's starting directory`. The real directory is the parent of home, not a path relative to the starting directory.
   - This conflicts with the goal of naming the directory truthfully.
   - Evidence: `cluster.go:267-270`, `shellwords.go:604-607`, and test rows at `cluster_test.go:612-613`.

No throwaway repositories were created.

Tool calls:
1. Bash: ran bash for pipeline, `&&` and subshell assignment scope and unquoted word splitting, and read git's documentation of `-C ""`. My context had the code but not the runtime shell and git behaviour.
