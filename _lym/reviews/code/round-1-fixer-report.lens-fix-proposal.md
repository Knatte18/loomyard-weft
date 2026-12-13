```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fix carried out. I ran nothing; each case below is traced by hand through the changed code and bash semantics.

**1. BLOCKING. F1, `splitShellSegments`/`endSegment` in `shellwords.go`, where a closer of `&&` or `||` counts as `persists`.**
- A trailing `&` backgrounds the whole and-or list, so an assignment closed by `&&` or `||` can still run in a subshell.
- Case: `d=/srv/target; git init /tmp/r; d=/tmp/r && true & git -C $d commit -m x`.
  - Bash keeps `d=/srv/target` and commits there.
  - The `d=/tmp/r` segment is opened by `;` and closed by `&&`, so the audit sets `d=/tmp/r` and passes the command.
- This leaves F1's "in the background" premise open. The shape is contrived.
- The claim "the shell surely runs it and keeps what it sets" in `mutatingGitCommands`' doc and in `doc.go`, and both stencils' "end it with … `&&` or `||`", are false for it.
- The fix is to clear `persists` for every segment of a list whose terminator turns out to be `&`.

**2. MEDIUM. F3, `rootContaining` and `record` rejecting any `$`, and the stencil text.**
- A repository built on an environment variable or `$$` now halts the round: `d=$PWD/.scratch/x; git init $d; git -C $d commit -m m`, or `d=.scratch/gitcheck-$$; ...`.
  - `d` keeps a literal `$`, so nothing is recorded and the commit counts.
- That fork follows the new prompt rule exactly: a plain `NAME=value` segment, at the start, used later.
- Neither stencil nor `doc.go` says that a value built from a variable the command never set is unresolvable. They list only "another command, by a loop or read, or from `$(...)`".
- The fix is one clause in both stencils and in `doc.go`.

**3. LOW. F6, the new `describeGitDirectory` branch for `../~` and `../$`.**
- `git -C ../$R commit` with `R` unset is an ordinary relative path into the parent directory.
- `cleanShellPath` returns `../$R` for it, so the error says it "climbs above its ~ or $ anchor". The fork wrote no anchor, and the printed path loses its `../`.
- The review's proposed prefix test cannot tell the climb marker from a real relative path.

**4. LOW. F2, `expand` testing only `" \t\n*?["`.**
- A command that sets `IFS` splits on other characters: `d='/tmp/r/x:-C:/srv/target'; git init /tmp/r; IFS=:; git -C $d commit -m x`.
- The audit keeps one word under `/tmp/r` and passes it, while git commits in `/srv/target`.
- Forgetting all variables, or leaving unquoted references unexpanded, once a word sets `IFS` would close it.

No throwaway repositories created. No tool calls made.
