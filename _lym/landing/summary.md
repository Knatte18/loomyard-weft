# Refuse a git commit that credits an LLM or links its session

Every session lym starts, on Claude and on Codex, now refuses a `git commit` whose command text holds either of these lines, in any letter case:

- a `Co-Authored-By` line naming Claude, Anthropic, Codex or OpenAI;
- a `Claude-Session` line.

Agents added these lines on their own, and nobody wants them.
The empty `attribution` setting only drops Claude Code's own instruction to add a line; it does not stop an agent that writes one.
The lines stayed in history where an agent commits straight to a lasting branch.

The refusal is a new row, `llm-credit`, in `internal/shellguard`.
Its steer tells the agent to make the same commit again without the line.
Its notice in the system prompt tells the agent never to add one.

## Design decisions

- The row has two patterns that must both match: a `git commit` in command position, and the line anywhere in the same command text.
  This covers one `-m`, several `-m`, `--trailer`, a heredoc and `$'...'`.
- A command that first writes the message to a file by heredoc and then commits with `-F` is refused too, since the line stands in the command.
- A message file is never read, so a line that stands only in a file given with `-F` passes.
  So does a commit made inside a script, a git alias or `eval`.
- The line must open after a newline, a quote or `--trailer`, so a message that mentions one mid-sentence passes.
- A line naming a person passes, unless the name or address holds one of the four names as a word, such as Claude Monet.
- A commit beside another command that holds such a line, such as a `grep` for it, is falsely denied.
- The `--amend` row's reading of `git` and its flags moved into a function both rows use; what that row matches is unchanged.
- No shipped stencil, spec or skill told an agent to add such a line, so none changed.
- The credit block a landing appends is unchanged.

`internal/shuttleengine/claudeengine/testdata/settings-golden.json` does not hold the new row.
No Go file names it, so it was left as it is.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
