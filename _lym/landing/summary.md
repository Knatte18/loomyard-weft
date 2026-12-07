# Refuse an interpreter script that writes files in the shell guard

The shell-edit guard refused `sed -i`, `perl -i`, and a heredoc, redirect or `tee` into a source file.
A script fed to an interpreter wrote the same files with nothing to stop it.
For example, `python3 - <<'PY'` followed by a body that calls `Path(...).write_text(...)` went through.

## What changes

- `internal/shellguard/interpreter.go` adds `interpreterWritePattern`, which the shell-edit row now matches beside its in-place edit and redirect patterns.
  It refuses a `python`, `python3`, `perl`, `ruby`, `node`, `nodejs` or `php` run in command position that gets its script in the command:
  through an inline script flag (`-c`, `-e`, `-ne`, `-r`, `--eval`, `--print`), a heredoc or here-string on its own command,
  or, at the top level, a heredoc whose operator line pipes into it (`cat <<'PY' | python3`).
  It reads every scope the other rows read: the top level and a single- or double-quoted `sh -c` script.
- The run is refused only when the rest of the command string holds a file write call from a closed list:
  `.write(` and `.writelines(`, `write_text`, `write_bytes`, `writeFile`, `writeTextFile`, `appendFile`, `createWriteStream`, `fwrite`, `file_put_contents`, a fileinput `inplace=`,
  or an `open` whose arguments hold a `>` (Perl) or a quoted `w`, `a` or `x` mode (Python, Ruby).
- The row's steer and notice now name the route: a python, perl, ruby, node or php script given inline or by heredoc that writes files.
  The rendered Claude settings golden changes with it.
- The publish row's code moves unchanged from `rows.go` to `publish.go`.
  `rows.go` drops under the 1000-line cap, and its file-length ratchet entry goes.
- The package doc and the shell-edit row's comment state what the new match lets through and what it falsely denies.

## Design decisions

- The match extends the shell-edit row rather than adding a row.
  The refusal is the same one with the same way forward, edit with the edit tools, so agents see one rule and one steer.
- An interpreter's inline script is refused only when it holds a write call.
  Reading or printing one-liners such as `node -e "console.log(...)"` or `python3 -c "print(open('f').read())"` keep working.
- Like every row it reads static text, so it is a guardrail and not a barrier.
  A script written to a file and run, one piped in from anything but a heredoc, another interpreter, and a write through a call outside the list (a rename, a copy) pass.
  A write method aimed at standard output, such as `sys.stdout.write`, is falsely denied, and so is a write call in a later command after an inline script, since the scan reads the rest of the command string.
- Subagents need no change to their brief.
  The guard runs as a PreToolUse hook on every Bash call of the session, a subagent's calls included, so the new match reaches them as it reaches the session.

## Tests

`TestRows_PatternsDenyAndAllow` gains shell-edit rows run under a real `grep -E`:
denied heredoc, inline-flag and piped-heredoc scripts across Python, Perl, Node, Ruby and PHP, one inside a `bash -c` script;
and allowed reading and printing scripts, a script file, the interpreter as an argument and a write call named in a `grep`.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
