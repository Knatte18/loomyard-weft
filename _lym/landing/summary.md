# Refuse a git commit that credits an LLM or links its session

Agents add a `Co-Authored-By` line for Claude, or a `Claude-Session` link, to commit messages on their own,
and the operator wants neither.
Claude Code's `attribution` setting only drops its instruction to add the line, so it does not stop an agent that writes it.
The line stays in history wherever an agent commits straight to a lasting branch.

A new `llm-credit` shell guard row in `internal/shellguard` refuses a `git commit` whose command text holds either:

- a `Co-Authored-By` line naming Claude, Anthropic, Codex or OpenAI, or
- a `Claude-Session` line.

Matching ignores letter case and covers one or several `-m` flags, `--trailer`, and a heredoc in the same command.
The refusal tells the agent to make the same commit again without the line,
and the row's notice tells it never to add one.
A `Co-Authored-By` line naming a person passes, as does a command that mentions such a line without committing.
The row has no config key and is installed for every run, like the `git commit --amend` row.

## Design decisions

- This is a command guard only.
  It adds no git hook and changes no git config, and it never reads a message file.
- It is a guardrail, not a barrier.
  A line that stands only in a `-F` file passes, as does a commit made inside a script file or behind a git alias.
  The comment on `llmCreditRow` lists the other forms that pass.
- It accepts some false denies, also listed in that comment.
  Examples are a co-author whose own name holds one of the four names as a word,
  and a commit message that quotes such a line at the start of a line.
- The commit match also reads past closed heredocs, so writing a message to a file and then committing it in one command
  is refused when the heredoc holds the line.
- The `--amend` row now shares its `git commit` matcher with the new row,
  and the in-place edit match shares the heredoc prefix.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
