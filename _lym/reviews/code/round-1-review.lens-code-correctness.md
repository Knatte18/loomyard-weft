```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each branch of the new shell-edit match through the rendered Claude hook (`settings-golden.json`, run with `sh -c`) on concrete payloads.

**Branches and the cases I ran**

- **`scriptInterpreterPattern` (command word).** Correct.
  - Denied as expected: `python3.12 -c …`, `/usr/bin/python3 -c …`, `env|sudo python3 -c …`.
  - Allowed as expected: `python3x -c …`, `mypython3 -c …`, `nodemon -e …`.
  - An empty command and a bare `python3` are allowed.
- **`inlineScriptFlagPattern`.**
  - Correct for `-c`, `-e`, `-p`, `-r`, `--eval`, `-ne`, an attached script (`-c"…"`, `-e'…'`), and flags placed before it (`-I`, `-X utf8`, `-W ignore`).
  - Wrong for `perl -E` (missed) and for `node -r`, `perl -c` and a script file's own `-p`/`-c` argument, which it misreads as an inline script.
- **The heredoc and here-string branch.** Correct for `&lt;&lt;'PY'`, `&lt;&lt;PY` and `&lt;&lt;&lt;"…"`. A single- or double-quoted `bash -c` script with `node &lt;&lt;EOF` is denied.
- **The piped-heredoc alternative.**
  - Correct at the top level: `cat &lt;&lt;'PY' | python3` is denied, `cat x.py | python3` is allowed.
  - Not applied inside a `sh -c` script: `bash -c 'cat &lt;&lt;EOF | python3 … EOF'` is allowed.
- **`commandStringRestPattern`.** Correct: it stops at the command value's closing quote, so a write call in the description field doesn't deny. It does run into later commands; see finding 4.
- **`fileWriteCallPattern`, write-method names.** Correct for `.write(`, `write_text`, `writeFileSync`, `appendFileSync`, `file_put_contents`, `fwrite`, `inplace=` and `Path.open('w').write`. Misses `os.replace` and `shutil.copy`, as the comments state.
- **`fileWriteCallPattern`, the `open` branch.**
  - Correct for `open('f','w')`, `mode='w'`, `'wt'`, `'x'`, Perl's `"&gt;"` and `"&gt;f"`, Perl's paren-less `open my $h, "&gt;"`, and `"&lt;"` (allowed).
  - Wrong for an `open` whose path holds a nested call, an `r+` mode, and a mode in escaped double quotes inside a double-quoted `-c`.
- **`shellEditPattern` alternation.** Correct: the old in-place-edit and redirect cases behave as at base (`cat &gt; notes.md &lt;&lt;EOF …` was denied at base too).
- **Steer and notice text.** Correct: they carry no forbidden quote or backslash, and the golden shows them rendered.

**Findings**

1. **MEDIUM, design, `internal/shellguard/interpreter.go:45-46` (`fileWriteCallPattern`, `open` branch).** The scan over `open`'s arguments stops at the first `)` and allows only a `w`, `a` or `x` mode.
   - So these pass: `python3 -c "import json; json.dump(d, open(os.path.join(a, 'f.json'), 'w'))"`, a heredoc with `with open(os.path.join(a, b), "w") as f: json.dump(d, f)`, `with open(str(p), 'w') as f: json.dump(d, f)`, and `json.dump(d, open(p, 'r+'))`.
   - Each is an inline or heredoc script that writes a file, which the goal asks the guard to refuse.
   - Also passing: `python3 -c "open(p, \"w\"); json.dump(d, f)"`. In the JSON payload, a shell-escaped `\"` becomes `\\\"`, which `(\\"|')` cannot close after the mode.
   - The `rows.go:708` comment says a script "holding a call fileWriteCallPattern names" is refused. These scripts hold such an `open` and pass, so the comment and `doc.go` misstate the limit.
   - Evidence: the hook runs above, and `interpreter.go:43-46`.
2. **MEDIUM, design, `internal/shellguard/interpreter.go:36` (`inlineScriptFlagPattern`).**
   - The flag class `[cerp]` is lowercase only, so `perl -E 'open my $h, "&gt;", "f.go"; print $h 1'` passes. Perl's `-E` is its everyday inline-script flag.
   - `ruby -i -pe 'gsub(/a/,"b")' f.go`, `ruby -pi -e …` and `ruby -i.bak -pe …` edit files in place from an inline `-e` script and pass. `perl -i`, the same route, is refused.
   - Evidence: the hook runs in the second probe batch.
3. **LOW, consistency, `internal/shellguard/rows.go:709` and `doc.go:38-40`.** A heredoc piped into the interpreter is matched only at the top level.
   - `bash -c 'cat &lt;&lt;EOF | python3\nopen("f","w").write(1)\nEOF'` passes.
   - `interpreter.go:51` states the top-level limit. The row comment's "piped in other than from a heredoc on its line" passes, and `doc.go`'s "or a heredoc whose operator line pipes into it", read with `doc.go:19`'s promise that a shell `-c` script is read the same way, imply it is refused inside a `sh -c` script.
   - Evidence: the hook run, and `interpreter.go:56-57`, where the pipe alternative uses `commandFieldPattern` and `shellUnitPattern` only.
4. **LOW, consistency, `internal/shellguard/interpreter.go:36` and `rows.go:712`.** Any argument word ending in c, e, r or p counts as an inline-script flag, even when no script is given in the command.
   - These are falsely denied: `node -r ts-node/register a.ts; grep writeFile x`, `perl -c script.pl &amp;&amp; echo "f.write(1)"`, `python3 build.py -p &amp;&amp; grep -rn writeFile src`, and `node build.js -c config.json; grep -n "fs.writeFile" src/a.js`.
   - Each needs a write-call spelling later in the command.
   - The documented false deny covers only "a write call in a later command after an interpreter given its script in the command". These interpreters were given a script file, so the comments understate what is falsely denied.
   - Evidence: the hook runs above.

Tool calls (one):
- Ran the boundary cases through the rendered hook (empty command, piped heredoc in a `-c` scope, escaped quotes, flag spacing). The manifest's earlier probes didn't cover these branches.

I created no throwaway repositories.
