# Refuse an interpreter script that writes files in the shell guard

The shell-edit guard refused `sed -i`, `perl -i`, and a heredoc, redirect or `tee` into a source file.
A script fed to an interpreter wrote the same files with nothing to stop it.
For example, with `shuttle.deny_python` off, `python3 - <<'PY'` followed by a body that calls `Path(...).write_text(...)`
went through; with it on, as by default, the separate python guardrail refuses that command.

Closes #424

## What changes

- The shell-edit row now also matches `interpreterWritePattern`, in `internal/shellguard/interpreter.go`.
  It covers a `python`, `python3`, `python3.<minor>`, `perl`, `ruby`, `node`, `nodejs` or `php` run in command position
  that gets its script in the command:
  through an inline script flag (a single-dash flag word ending in `c`, `e`, `r`, `p` or `E`, or `--eval` or `--print`),
  or through a heredoc or here-string on its own command.
  It reads the top level and a single- or double-quoted `sh -c` script.
  At the top level only, it also covers a heredoc whose operator line pipes into the interpreter (`cat <<'PY' | python3`).
- Such a run is refused only when the rest of the command string holds a file write call from a closed list:
  `.write(` and `.writelines(`, `write_text`, `write_bytes`, `writeFile`, `writeTextFile`, `appendFile`,
  `createWriteStream`, `fwrite`, `file_put_contents`, a fileinput `inplace=`,
  or an `open` whose arguments hold a `>` or a quoted `w`, `a`, `x` or `r+` mode.
- `ruby -i` is refused as `perl -i` is, by the shell-edit row and the read-only write row.
- The refusal texts, the Claude and Codex edit directives and `docs/overview.md` name the new refusals.
  The rendered Claude settings golden changes with them.
- The publish row's code moves from `rows.go` to `publish.go`, and the `rows.go` file-length ratchet entry goes.

## Design decisions

- The match extends the shell-edit row rather than adding a row,
  since the way forward is the same: edit with the edit tools.
- An inline script is refused only when it holds a write call,
  so this row leaves reading and printing one-liners such as `node -e "console.log(1)"` alone.
- Like every row it reads static text, so it is a guardrail and not a barrier.
  A script written to a file and run, one piped in from anything but a heredoc, another interpreter,
  and a write through a call outside the list (a rename, a copy) pass.
- A write method aimed at standard output, such as `sys.stdout.write`, is falsely denied.
  So is a write call in a later command after a flag word such as `node -r` or `perl -c`,
  since the scan reads the rest of the command string.
- Subagents need no change to their settings: the guard is a `PreToolUse(Bash)` hook, which covers their calls too.

## To check by hand

- The `open` match (`fileWriteCallPattern` in `internal/shellguard/interpreter.go`)
  passes a write mode that follows parentheses nested more than one level deep.
- Check that the `ruby` in-place switch cluster (`inPlaceEditCommandIn` in `internal/shellguard/rows.go`)
  matches the forms you expect.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
