---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/llmcredit.go#llmCreditLinePattern
    summary: "A credit line with a tab after the colon, an unquoted value, a quoted name or a name run together as ClaudeCode still passes, and no comment states these gaps"
    fix: "In `llmCreditLinePattern`, replace the span `([^\"\\\\']*[^A-Za-z\"\\\\'])?` that follows `[[:space:]]*[:=]` of the co-authored-by alternative with `(([^\"\\\\']|\\\\t)*([^A-Za-z\"\\\\']|\\\\t))?`, so a JSON-escaped tab may stand in the line; the literal is a Go raw string, so write the backslashes as the neighbouring `\\\\t` is written. Then add to the comment inside `llmCreditRow` that a line given as an unquoted value, as in -m Co-Authored-By:Claude, a name behind a quote or an apostrophe on the line, and a name run together with other letters, such as ClaudeCode, pass. Add no test row."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shellguard/llmcredit.go#llmCreditRow
    summary: "A commit behind an environment assignment, a brace group, an exclamation mark or another wrapper command passes, and the row's comment does not say so"
    fix: "Extend the comment inside `llmCreditRow` where it lists what passes: a commit behind an environment assignment, as in GIT_EDITOR=true git commit, behind { or !, or behind a wrapper command the shared prefix does not list, such as timeout, passes too. Leave `commandWordPrefixPattern` in rows.go as it is, since every command row shares it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shellguard/llmcredit.go#llmCreditLinePattern
    summary: "A commit message that quotes such a line mid-sentence is refused, while the pattern's comment and the change description say a mid-sentence mention passes"
    fix: "In the comment of `llmCreditLinePattern`, limit the claim to a mention with no quote directly before it. In the comment inside `llmCreditRow`, add to the false denials a message that mentions the line right after a quote or at the start of a line, as in git commit -m \"Refuse 'Co-Authored-By: Claude' lines\". In `_lym/landing/summary.md`, change the design decision that says a message that mentions one mid-sentence passes so it says that it passes only when no quote stands directly before the mention. Leave the pattern as it is: it cannot tell a quote inside a message from one that opens it."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shellguard/amend.go:1
    summary: "The file header names only the amend deny's steer, notice and pattern, but the file now also holds the shared git commit matcher"
    fix: "Extend the header comment of `internal/shellguard/amend.go` to say that the file also holds the pattern matching a git commit command. Do not name the other row that uses it."
---

The diff builds what the board entry asks for.
The row refuses the listed lines through `-m`, several `-m` and a heredoc in the same command, in any letter case, and installs in every session on both engines.
The findings concern rare spellings and comments that state the row's limits incompletely.

I rebuilt both patterns by hand from the source, with `EOF` as the only heredoc delimiter, and ran them with GNU grep 3.12 over JSON payloads.
`lym gate test` passed: tier 0 on `internal/shellguard`, `claudeengine`, `codexengine` and `internal/shuttleparity`, and tier 1 on the first three.

### [LOW] Some spellings of a credit line pass unstated

**Location:** `internal/shellguard/llmcredit.go`, `llmCreditLinePattern`

**Issue:** The span between the colon and the name excludes every backslash, so a tab, which JSON encodes as `\t`, ends the match.
`git commit` with `Co-Authored-By:<tab>Claude <x@y>` passed in my run.
So did the unquoted `-m Co-Authored-By:Claude` and `-m Claude-Session:https://...`, a line with an apostrophe before the name, and `Co-Authored-By: ClaudeCode <x@y>`.
The code-correctness lens saw the same for a name in double quotes.
The comments list other gaps and none of these.
The lens rated this MEDIUM; I rate it LOW, since the spellings agents write, a quoted message or a heredoc with `Co-Authored-By: Claude ...`, are all refused.
I ran the pattern with the proposed span: it matches a tab before or after the name, and four of the existing pass cases still do not match.

### [LOW] A commit behind an assignment or a brace group passes unstated

**Location:** `internal/shellguard/llmcredit.go`, the comment inside `llmCreditRow`

**Issue:** `GIT_EDITOR=true git commit -m x -m 'Co-Authored-By: Claude <x@y>'` passed in my run.
So did the forms with `env A=b`, `timeout 60`, `!` and `{ ...; }`.
`commandWordPrefixPattern` admits none of them, a limit every command row shares.
The row's comment is where the record wants let-through forms stated, and it leaves these out.

### [LOW] A quoted mention inside a message is refused

**Location:** `internal/shellguard/llmcredit.go`, the comments of `llmCreditLinePattern` and `llmCreditRow`

**Issue:** The pattern's comment says "so a message that names one mid-sentence is no match", and the change description says the same.
`git commit -m "Refuse 'Co-Authored-By: Claude' lines"` was refused in my run, and so was a message with `\"Claude-Session: x\"` in it, because any quote opens the line.
The record's pass cases cover only commands that do not commit, so the behaviour is acceptable and the wording is what needs correcting.

### [NIT] The header of amend.go is out of date

**Location:** `internal/shellguard/amend.go:1`

**Issue:** The header says the file holds "the steer, notice and pattern of the amend deny".
The file now also declares `gitCommitCommandIn`, which `llmcredit.go` uses too.

## Focus answers

- **Spellings that pass:** see F1 and F2.
  `--message="..."`, an attached `-m"..."`, CRLF line ends and `printf` piped into the commit are all refused.
- **False denials:** both patterns must match, in Claude's and in Codex's rendering.
  A commit beside a `grep` for the line, and a name or address holding one of the four words, are refused as the comment or the change description says.
  The quoted mention is F3.
  `git log --grep`, `git commit-graph` beside a `grep`, and a heredoc body that only mentions a commit pass.
- **Heredocs and the extraction:** a commit after a closed heredoc, inside `$(...)` before the commit, and on the heredoc's own line is reached.
  One inside a `bash -c` after a heredoc is not, as `doc.go` states.
  The amend and shell-edit patterns concatenate to the same text as before.
- **Shipped text:** no file under `contracts` or `plugins` tells an agent to add such a line, and the change description says so.
- **Every session:** the row hangs on `SwitchNone`, which both engines always install and announce.
  The row counts in the Claude settings tests are updated.
  `settings-golden.json` lacks the row, but no Go file names it, and the change description says so.

## Rejected

- Widening the shared command prefix to admit assignments and `{`: it would change every command row, which the board entry does not ask for.
- `settings-golden.json` without the new row: no test reads it, and it was already out of date at the merge base.
- `--trailer Co-Authored-By=Ann -m claude`, unquoted, is refused by mistake: too rare to act on.
