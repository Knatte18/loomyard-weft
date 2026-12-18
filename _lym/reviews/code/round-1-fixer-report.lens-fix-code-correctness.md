```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed in `internal/burlerengine`, from the inherited context only.

The signature and callers hold: `splitShellSegments` is unchanged for `cluster.go`, and `endOfHereDocumentBodies` and `mayRunShellCode` each have one caller, which fits them. The new rows each depend on their part of the fix, going by the red-check runs and by reading the code. All findings below come from reading the code; I ran none of the inputs.

1. **MEDIUM**: `shellCodeRunners` / `shellCommandWrappers`: `sudo -s <<E` and `sudo -i <<E` still go unread.
   - Input: `sudo -s <<E\ngit push\nE`.
   - `mayRunShellCode` treats `sudo` as a wrapper, but no word is unreadable or a runner, so the body is skipped.
   - `sudo -s` and `sudo -i` run a shell that reads the body. The old splitter read it, so F4's premise (stdin-running commands newly unread) still holds for this form.

2. **LOW**: `mayRunShellCode`, `names := words[:1]`: a `(` followed by a space hides an unreadable command name.
   - Inputs: `( $SHELL <<E\ngit push\nE\n)`, `( sudo $SH <<E …` and `cat <<E | ( $SHELL )\ngit push\nE`.
   - `words[0]` is `(`, which is neither unreadable nor a wrapper once trimmed, so the body is skipped.
   - The changed doc comment says "a command name holds a $ or backquote" counts, and these are command names.

3. **LOW**: `namesShellCodeRunner` / the whole-command rule: a runner hidden in a redirect target is missed.
   - Input: `cat <<E > >(bash)\ngit push\nE`.
   - The word `(bash)` is dropped as the `>` target, so it never reaches the check and the body is skipped.
   - The new doc text says any word outside the bodies that names a runner counts.

4. **LOW**: the whole-command scope together with the `.` runner: an ordinary `.` argument anywhere now turns body skipping off.
   - Input: `find . -name x\ncat <<E > notes\ngit push\nE`.
   - `.` matches as a runner, so this is reported as mutating, although the body is plain data. Before this fix it was not reported, because only the opening line was checked.
   - It errs on the safe side, but it brings back the false positive the change set out to remove, for commands holding `find .`, `grep -r x .` or `jq .`.

Further tool calls: none.
