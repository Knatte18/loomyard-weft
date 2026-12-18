```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes, ran it by hand on concrete inputs, and checked bash's own behaviour on the edge inputs with bash 5.3.9.

**Function / branch — case run — result**
- `splitShellSegments` here-document opening, `shellwords.go:399-415`:
  - `cat <<E`, `cat << E`, `cat <<-E`, `<<\E`, `<<"E"`, `<<''` (empty delimiter), `cat <<E>out`: correct.
  - `<<<` here-string: correct, it opens no here-document.
  - `cat <<$'E'`: wrong. The delimiter is read as `$E`, but bash uses `E`. See F2.
- `endWord` delimiter capture, `:319-322`:
  - The word after `<<` becomes the delimiter even though it is dropped as a word: correct.
  - The `<<` with no word before a newline: `endSegment` resets `readsDelimiter`: correct.
- Newline branch, `:416-425`:
  - `;` inside the opening line (`cat <<A; cat <<B`): both bodies are queued, correct.
  - Trailing newline as the last rune: correct.
  - `cat <<E |` followed by the body and then `sh` on a later line: wrong. See F1.
- Arithmetic counter, `:446-455`:
  - `echo $((1 << 2))` and `for ((i=0;i<3;i++))`: correct.
  - `((cd a) )`: the count stays at 1, so later `<<` are read as shifts and their bodies are read as commands. That is the old, safe behaviour, so no finding.
  - `$[1<<2]` and `${s//<</y}`: wrong. See F2.
- `mayRunShellCode`, `:480-497`:
  - `bash <<E`, `cat <<E | /bin/sh`, `$SHELL <<E`, `x=1 eval …`, and an empty segment: correct.
  - `ssh host <<E`, `parallel <<E`, `tcsh <<E`, `sudo $SHELL <<E`: wrong. See F4.
  - The issue's loop: no word is a runner, correct.
- `endOfHereDocumentBodies`, `:503-523`:
  - Body with an empty line, `<<-` with tabs, two documents in order, delimiter on the last line with no newline: correct.
  - Unterminated body: runs to the end of the command, as the doc comment says. Correct on its own terms, but it turns every misread delimiter into a blind spot. See F2.
- Persists and variable tracking (the `compound = true` that a here-document already set): unchanged.
  - Dropping body segments now stops a body's `cd` or `git init` from moving the audit's directory or recording a repository. That is correct, and better than before.

**Findings**

**F1 — BLOCKING, design.** `internal/burlerengine/shellwords.go:421,425`: checking only the opening line misses shells that run the body from outside that line, so a real git mutation in the body goes unread.
- Old code caught each of these; the new code reads none of the body.
- Multi-line loop: `while read l; do\n eval "$l"\ndone <<'E'\ngit push\nE`. `segments[lineStart:]` holds only `done`.
- Pipe continued after the body: `cat <<E |\ngit push\nE\nsh`. bash ran the body through `sh` (case 5 printed `piped-body-ran`).
- Group or subshell piped to a shell on a later line: `(cat <<E\ngit push\nE\n) | bash`.
- This breaks the goal's "unless the heredoc feeds a shell".
- Evidence: `shellwords.go:421` (`mayRunShellCode(segments[lineStart:])`), `:425` (`lineStart` reset at every newline).

**F2 — MEDIUM, design.** `internal/burlerengine/shellwords.go:319-320,399,503-523`: a `<<` the audit misreads now makes it skip everything to the end of the command, so a later `git push` goes unread.
- Before the change, a misread only dropped one word.
- Each case below was confirmed with bash (cases 1–4), and bash ran the line after it:
  - `cat <<$'E'`: bash's delimiter is `E`; the audit's is `$E`.
  - `x=$(cat <<E\nfoo\nE)`: bash ends the body at `E)` with a warning; the audit's line `E)` never equals `E`.
  - `echo $[1<<2]`: the audit opens a here-document with delimiter `2]`.
  - `echo ${s//<</y}`: the audit opens one with delimiter `/y}`.

**F3 — MEDIUM, design.** `internal/burlerengine/shellwords.go:421-422`: an unquoted delimiter's body is skipped even though bash runs the command substitutions in it.
- bash ran `$(\n… \n)` inside an unquoted body (case 6 printed `substitution-ran`).
- Old code split such a body at newlines and `;`, so `cat <<E\n$(\ngit push\n)\nE` or `$(:; git push)` were caught; now they are missed.
- `summary.md:21` says the audit does not read `$(...)` on an ordinary line either. That claim is false for these multi-line and `;` forms: the splitter does read them.

**F4 — MEDIUM, design.** `internal/burlerengine/shellwords.go:48,486`: the `shellCodeRunners` list misses commands that run their stdin as commands, so bodies fed to them are newly unread.
- Missing commands:
  - `ssh host` and `su`, which run a remote or login shell.
  - `parallel`, which runs each line as a command.
  - `csh`, `tcsh` and `fish`.
  - Versioned names such as `bash5`.
- The check for an unreadable `$` or backquote name looks only at the segment's first word, so `sudo $SHELL <<E` and `env $SH <<E` are not matched.
- Old code read all of these bodies.

**Tool calls**
1. Bash: ran bash 5.3.9 on six here-document edge inputs. My context had the audit's parsing but not bash's actual behaviour on them.

No throwaway repository created.
