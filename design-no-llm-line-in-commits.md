# Refuse a commit that carries the Co-Authored-By line Claude adds

`no-llm-line-in-commits` · Task · bug, process, shuttle · running · Code-Burler-Review

## Seen

On 2026-12-22 the orch of the hub `ten` made commits by hand, with the operator's leave,
and wrote a `Co-Authored-By` line for Claude into the commit messages.
Lym does not add that line. Claude adds it on its own, and the operator neither asks for it nor wants it.

The hub's `.claude/settings.local.json` did hold lym's `attribution` setting with an empty `commit` and `pr`.
That setting only removes Claude Code's own instruction to add the line; it does not stop an agent that writes it.

A `Claude-Session: https://claude.ai/code/session_...` line has come into commits the same way,
among them `96647d588` on Loomyard's own `main`.

It shows where an agent commits straight to a branch that stays, as an orch does.
A run's own commits are squashed at landing under lym's message.

## Wanted

One more row in `internal/shellguard`, built like the `--amend` row in `amend.go`:

- It refuses a `git commit` whose command text holds a `Co-Authored-By` line naming Claude, Anthropic, Codex or OpenAI,
  or a `Claude-Session` line, in any letter case.
- It covers a message given with `-m`, with several `-m`, and by a heredoc in the same command.
- Its steer tells the agent to make the same commit again without that line.
- Its notice, in the system prompt, says that a commit message carries no such line, so most agents never write it.
- It holds in every session lym starts, the orch included, on Claude and on Codex, as the `--amend` row does.
- A `Co-Authored-By` line naming a person passes.
- A command that only mentions such a line without committing, such as a `git log --grep` or a `grep`, passes.

Lym's own `Created using` block is no part of this problem: it stays exactly as it is, and this task changes nothing about it.

## Not wanted

- No git hook, no `core.hooksPath` and no change to a repository's git config: the operator does not want commit hooks.
- No reading of a message file. A message given with `-F <file>`, or a commit made inside a script, passes;
  say so in the row's comment, as the `--amend` row does for what it lets through.

## Also

Check whether text lym ships tells an agent to add such a line, and remove it.

Once this is deployed, the loomyard orch asks `ten:orch` to remove its local `.git/hooks/commit-msg`.
