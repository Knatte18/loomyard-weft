# Strip lines that name an LLM as author from every commit made in a lym session

`no-llm-line-in-commits` · Task · bug, git, shuttle · draft

## Seen

On 2026-12-22 the orch of the hub `ten` made commits by hand, with the operator's leave,
and wrote a `Co-Authored-By` line for Claude into the commit messages.
The operator's rule is that an LLM is never named as an author: it is a tool, not an author.
Lym's own credit block, `Created using` with LoomYard and the engines as its items, names tools and is right as it is.

The hub's `.claude/settings.local.json` did hold lym's `attribution` setting with an empty `commit` and `pr`.
That setting only removes Claude Code's own instruction to add the line.
It does not stop an agent that writes the line itself, or one told by another text to add it.

A second line leaks the same way: `Claude-Session: https://claude.ai/code/session_...`.
It stood in the first commit of the tenter repository until that history was rewritten,
and it stands in some commits on Loomyard's own `main`, such as `96647d588`.
The hub orch of loomyard wrote the one in tenter, following a harness reminder.

`ten:orch` then put a `commit-msg` hook in its own clone's `.git/hooks`.
It is a workaround in one clone, and it does not catch `Claude-Session`.
The operator wants the guard in lym, for every hub, and not in the tenter repository.

## Cause

Lym has its own git hooks directory (`gitexec.HooksDir`), which holds only the post-checkout hook
(`internal/fabricengine/hook.go`).
Only a git that lym itself starts gets `core.hooksPath` set to it.
A plain `git commit` typed by an agent in a lym session runs the hooks of the repository, so nothing of lym sees the message.

## Wanted

- A commit made in any lym session, by any role and engine, in any repository, carries no line that names an LLM as an author or links to its session.
  That covers `Co-Authored-By` naming Claude, Anthropic, Codex or OpenAI, and `Claude-Session`.
- The line is removed and the commit goes through; the agent is not stopped.
- `Co-Authored-By` lines naming people stay.
- The credit block stays word for word, its `Claude Code <noreply@anthropic.com>` item included, wherever it stands in a message.
  A test holds this, since a filter on the name or the address alone would remove it.
- A commit the operator makes outside a lym session is untouched.
- Nothing is written into the repository, its `.git/hooks` or its git config.

## Idea

Ship a `commit-msg` hook beside the post-checkout hook in lym's own hooks directory,
and point git at that directory through the environment of each session lym starts (`GIT_CONFIG_COUNT` and its keys).
`core.hooksPath` replaces the repository's own hooks, so check how those keep running in a session:
a repository's own `pre-commit` or `commit-msg` must not silently stop working.
Check too that lym's post-checkout hook does no harm when a session's plain git runs it.
Look at what `git commit --no-verify` does to the guard, and say in the change description what is left open.

Prove it with a real git commit through the environment a session gets, in a repository that has a hook of its own.

## Also

- Check whether text lym ships tells an agent to add such a line, and remove it.
- Session environment is also changed by `session-windows-and-env`; the two must not run at the same time if they touch the same files.
- Once this has landed and is deployed, `ten:orch` removes its local hook in `tenter/.git/hooks/commit-msg`.
