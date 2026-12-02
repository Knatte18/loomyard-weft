# heddle: never render CLAUDE.md into AGENTS.override.md

The `codex-file` render no longer carries the repository's `CLAUDE.md`.
Claude Code and Codex are different engines, and each instruction file now holds only what is written for its own engine.
`AGENTS.override.md` opens with the anchor's `AGENTS.md` when there is one, then holds the heddle entries aimed at it.
With no `AGENTS.md`, it holds only those entries.

Before, a hub with a `CLAUDE.md` and no `AGENTS.md` got the whole `CLAUDE.md`, with its `@` imports expanded, as the first part of the Codex file.
That handed Claude-only mechanics to Codex.
The copy also went stale: an override rendered before a branch rewrote `CLAUDE.md` kept the old text until the next render.

Closes #353

## What changes

- `heddleengine`: `fileText` no longer reads or expands `CLAUDE.md` for the `codex-file` target, and no longer returns an imports list.
  The `claude-file` target is unchanged: it still imports the anchor's `AGENTS.md` when the anchor holds no `CLAUDE.md`.
- `heddleengine`: the import record (`importrecord.go`, `codex-file-imports.json`) is deleted, since it only existed to re-render the Codex file when an imported file changed.
  `RenderRequest.Root` is removed with it, because the record was its only user; the render and the seam no longer pass it.
- `heddleengine`: `CLAUDE.md` leaves the `codex-file` row's re-render paths, so a take-in of `CLAUDE.md` no longer re-renders `AGENTS.override.md`.
  A take-in of `AGENTS.md` or of the override itself still does.
- `lym heddle show --help` now says where each file target's content comes from:
  `codex-file` opens with the anchor's `AGENTS.md` when there is one and never carries its `CLAUDE.md`,
  and `claude-file` imports the anchor's `AGENTS.md` when it holds no `CLAUDE.md`.
  `lym heddle --help` is unchanged.
- `docs/overview.md`, `internal/heddleengine/doc.go` and `pattern/PATTERN-engine-parity.md` state the new rule; the old fallback described in `doc.go` was wrong.

## Design decisions

A Codex session whose working directory holds a heddle-rendered `AGENTS.override.md` keeps not being pointed to the `CLAUDE.md` beside it.
The exception in `claudeFileIsUnread` already skipped that file, because the render used to carry it.
The code of the exception is unchanged; only the comments in `instructionfiles.go` change, to give the new reason:
the render does not carry the file, and pointing Codex at it would bring the Claude-only text back by another route.
An override without the heddle marker is the repository's own, and the `CLAUDE.md` beside it is still pointed to as before.

The behaviour that changes in `codexengine` is the launch manifest.
It now lists that `CLAUDE.md` as an omitted instruction-source item, with the reason `written for Claude Code; heddle's codex-file render holds the instructions written for Codex`.
It previously showed as native.
The omitted item also appears in the manifest's verdict.

## To check by hand

Not run by hand; the change is covered by the updated unit and integration tests only.

- In a hub whose repository has a `CLAUDE.md` and no `AGENTS.md`, `lym heddle show codex-file` prints only the heddle entries, with no `# CLAUDE.md` text.
- After `lym heddle render`, a Codex launch from that worktree lists `CLAUDE.md` as omitted in its manifest and does not name it in the developer instructions.
- A scratch directory rendered by an earlier build may still hold `codex-file-imports.json`.
  Nothing reads it any more; confirm no consumer outside `heddleengine` expects it.

## Merge danger

**Door:** two-way
**Blast radius:** codex
