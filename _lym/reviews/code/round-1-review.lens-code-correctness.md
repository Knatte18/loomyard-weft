```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff. I rebuilt the row's two patterns by hand from the source, with only the `EOF` delimiter for closed heredocs. I ran them with `/usr/bin/grep -E` over `jq`-encoded payloads. I did not run the Go tests.

**List: function or branch, case run, result**

| Function or branch | Case | Result |
|---|---|---|
| `gitCommitCommandIn` in the amend row | old and new pattern compared by reading | the concatenated text is the same, so correct |
| `afterClosedHeredocsPattern` in the shell-edit row | old and new concatenation compared by reading | same text, correct |
| `commitCommandPattern` | empty command, `git commit-tree x` | no match, correct |
| | bare `git commit` | matches, and the line pattern does not, so it passes; correct |
| | `msg=$(cat <<'EOF' … EOF)`, then `git commit -m "$msg"`, body with an apostrophe and quotes | denied, correct |
| | the same in a double-quoted `msg="$(…)"` | denied, correct |
| | 60 KB heredoc, then `git commit -F m` | denied in 0.04 s, correct |
| | `bash -c 'git commit -F m'` after a heredoc, or a heredoc closed inside the script | passes; `doc.go` states both limits |
| | `GIT_EDITOR=true git commit …`, `env A=b git commit …`, `{ git commit …; }` | passes, gap not stated (F2) |
| | commit after a comment holding an apostrophe | passes; the existing limit that `commandPositionPattern` states |
| `llmCreditLinePattern` | `--message="…"`, attached `-m'…'`, `printf 'x\n\n…'` | denied, correct |
| | person line | passes, correct |
| | tab after the colon, quoted name, unquoted value, `ClaudeCode` | passes (F1) |
| | message that quotes the line, or has it at a line start | denied, not stated (F3) |
| | `--trailer Co-Authored-By=Ann -m claude`, unquoted | falsely denied; too rare for a finding |
| `llmCreditRow` | no error path; both engines require all patterns to match | correct |
| | steer and notice text | no quote, backslash or line break, so the init check passes; correct |
| `anyLetterCase` | `claude-session`, `openai`; empty word gives an empty pattern, and no caller passes one | correct |

**Findings**

1. **MEDIUM, design, `internal/shellguard/llmcredit.go:53` (`llmCreditLinePattern`): credit lines that name Claude still pass, and no comment says so.**
   - These four passed in my run:
     - `Co-Authored-By: "Claude" <noreply@anthropic.com>` in a heredoc
     - `Co-Authored-By:<tab>Claude <x@y>`
     - unquoted `-m Co-Authored-By:Claude`, and the backslash-escaped form
     - `Co-Authored-By: ClaudeCode <x@y>`
   - Git reads the quoted, tab and unquoted forms as trailers; I checked those three in a throwaway repository.
   - Causes:
     - `[^"\\']*` stops at any JSON escape, so at `\t` and `\"`.
     - The opener list (line 51) has no bare word after a flag.
     - `([^A-Za-z]|$)` rejects `ClaudeCode`.
   - Evidence: `llmcredit.go:45-55`. The row comment at `:24-30` lists other gaps, not these.
   - Fix direction: admit `\\t` in the span after the colon, and state the remaining gaps in the row's comment. Admitting `\\"` freely would break the `person_line_before_a_message_naming_claude` row.

2. **LOW, design, `internal/shellguard/llmcredit.go:24` (row comment): a commit behind an environment assignment or `{` passes, and the comment does not say so.**
   - `GIT_EDITOR=true git commit -m x -m "Co-Authored-By: Claude <x@y>"` passes, as do the `env A=b` and `{ …; }` forms.
   - Cause: `commandWordPrefixPattern` (`rows.go:143`) admits neither. By the same prefix, the amend row has this limit too.
   - Fix direction: name the gap in the comment. Widening the shared prefix would change every row.

3. **LOW, consistency, `internal/shellguard/llmcredit.go:46`: a message that only mentions the line is denied when it quotes it or has it at a line start.**
   - `git commit -m "Refuse 'Co-Authored-By: Claude' lines"` is denied, and so is `git commit -m 'Refuse "Claude-Session: " lines'`.
   - So is a body line that opens `Claude-Session: is one key`.
   - The comment says "a message that names one mid-sentence is no match", and the quoted forms contradict it. The false denials listed at `:29-30` leave this out.
   - Fix direction: state it in both comments. The pattern cannot tell a quote inside a message from one that opens it.

**Tool calls (3)**
- Bash: ran the patterns over sample payloads, because no result was in context. It hit the shell's `grep` wrapper (ugrep), which refused the commit pattern, so I discarded it.
- Bash: the same run with `/usr/bin/grep` and the closed-heredoc branch added. All results above come from it.
- Bash: checked which spellings git reads as trailers, which the context does not show. I created `.scratch/gitcheck-code-correctness` for it and removed it.
