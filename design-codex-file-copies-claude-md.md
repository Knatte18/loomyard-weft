# heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md

`codex-file-copies-claude-md` · Note · bug, heddle, codex

Imported from [issue #353](https://github.com/Knatte18/loomyard/issues/353).

## Seen

In a hub whose repository has a `CLAUDE.md` and no `AGENTS.md`, heddle renders the `codex-file` target, `AGENTS.override.md`, as the whole of `CLAUDE.md` followed by the `agents-file` entries.
The rendered file opens with the `<!-- rendered by lym heddle ... -->` marker and then `# CLAUDE.md`, and `lym heddle show codex-file` shows the same: the worktree's current `CLAUDE.md` text first, then `lym-batching`, `lym-plan-edits-before-gate` and `lym-shell-directory`.

`AGENTS.override.md` should take the content of `AGENTS.md` and append lym's entries to it.
It should not fall back to `CLAUDE.md` when `AGENTS.md` is missing.

## Expected

With no `AGENTS.md`, the `codex-file` render holds only the heddle entries aimed at it, and never the text of `CLAUDE.md`.

## Why it matters

- `CLAUDE.md` is written for Claude Code and can name Claude-only mechanics; copying it into the Codex file hands those to Codex too.
- The copy goes stale: a worktree's `AGENTS.override.md` was rendered before a branch rewrote `CLAUDE.md`, and kept the old text (about 35 000 characters against the new 4 500) until the next render.
- The fallback is not documented in `lym heddle --help` or `lym heddle show --help`, so an operator cannot tell where the file's content comes from.
