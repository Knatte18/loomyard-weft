## Goal

```markdown
Imported from [issue #353](https://github.com/Knatte18/loomyard/issues/353).

## Seen

In a hub whose repository has a `CLAUDE.md` and no `AGENTS.md`, heddle renders the `codex-file` target, `AGENTS.override.md`, as the whole of `CLAUDE.md` followed by the `agents-file` entries.
The rendered file opens with the `<!-- rendered by lym heddle ... -->` marker and then `# CLAUDE.md`, and `lym heddle show codex-file` shows the same: the worktree's current `CLAUDE.md` text first, then `lym-batching`, `lym-plan-edits-before-gate` and `lym-shell-directory`.
`internal/heddleengine/doc.go:14` documents this fallback as intended.

## Operator decision (2026-12-01)

The codex file never carries `CLAUDE.md`: Claude Code and Codex are two different engines, so each file holds only what is written for its own engine.
The documented fallback is wrong and changes with the code.

## Expected

`AGENTS.override.md` takes the content of `AGENTS.md`, when there is one, and appends lym's entries to it.
With no `AGENTS.md`, the `codex-file` render holds only the heddle entries aimed at it, and never the text of `CLAUDE.md`.

## Why it matters

- `CLAUDE.md` is written for Claude Code and can name Claude-only mechanics; copying it into the Codex file hands those to Codex too.
- The copy goes stale: a worktree's `AGENTS.override.md` was rendered before a branch rewrote `CLAUDE.md`, and kept the old text (about 35 000 characters against the new 4 500) until the next render.
- The fallback is not documented in `lym heddle --help` or `lym heddle show --help`, so an operator cannot tell where the file's content comes from.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Codex gets no CLAUDE.md in a heddle-rendered worktree

Decision: Option B: keep the claudeFileIsUnread exception in internal/shuttleengine/codexengine/instructionfiles.go and reword it, so a Codex session in a worktree whose AGENTS.override.md is heddle-rendered gets no CLAUDE.md, neither copied into the override nor pointed to as unread.

Rationale: The operator's rule is that each instruction file holds only what is written for its own engine. Pointing Codex at CLAUDE.md would bring the Claude-only text back by another route; heddle's codex-file render already carries what is written for Codex.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
