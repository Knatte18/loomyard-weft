# The Codex instruction file never carries CLAUDE.md

In a repository with a `CLAUDE.md` and no `AGENTS.md`, the heddle `codex-file` render wrote `AGENTS.override.md` as the whole of `CLAUDE.md`, imports expanded, followed by the entries aimed at Codex.
With both files present it carried both.
`CLAUDE.md` is written for Claude Code and can name Claude-only mechanics, so the copy handed those to Codex.
The copy also went stale: an `AGENTS.override.md` rendered before a branch rewrote `CLAUDE.md` kept the old text until the next render.

Each instruction file now holds only what is written for its own engine.
`AGENTS.override.md` opens with the anchor's `AGENTS.md` when there is one, followed by the heddle entries aimed at it, and never holds the text of `CLAUDE.md`.

## Changes

- `internal/heddleengine/render.go`: the `codex-file` case of `fileText` reads `AGENTS.md` alone; `fileText` no longer returns an import list.
- `internal/heddleengine/importrecord.go` is deleted.
  It recorded the files `CLAUDE.md` imported so a change to one re-rendered the Codex file; with no import carried there is nothing to record.
  `Seam.TookIn` drops the matching re-render, and `CLAUDE.md` leaves the `codex-file` row's re-render paths in `target.go`.
- `RenderRequest.Root` is removed: only the import record read it.
- `lym heddle show --help` now says where each file target's opening comes from:
  `codex-file` opens with `AGENTS.md` and never carries `CLAUDE.md`;
  `claude-file` imports `AGENTS.md` when the anchor holds no `CLAUDE.md`.
- `internal/shuttleengine/codexengine/instructionfiles.go` keeps its behaviour, and its comments state the new reason.
  A Codex launch points the session at each `CLAUDE.md` it does not read itself, but skips the one beside a heddle-rendered `AGENTS.override.md` in the working directory.
  The reason used to be that the render carried that file; it is now that the render holds the instructions written for Codex.
  The package doc and `docs/overview.md` say the same.

## Design decisions

- A Codex session in a worktree whose `AGENTS.override.md` heddle rendered gets no `CLAUDE.md`, neither copied into the file nor pointed to as unread.
  Pointing to it would bring Claude-only text back to Codex by another route.
  A `CLAUDE.md` beside an `AGENTS.md` or below the working directory is still pointed to, as before.
- A `codex-file-imports.json` left in a worktree's scratch directory by an earlier render is no longer read or written; it is inert and is left in place.

## Tests

- `TestRender/CodexFileOpensWithRootAgentsAndNeverCarriesClaudeMd` pins the file for `AGENTS.md` alone, `CLAUDE.md` alone, both and neither.
  Its `CLAUDE.md`-alone and both-files rows fail on the old code.
- `TestSeam`'s take-in rows for a changed `CLAUDE.md` now expect only `CLAUDE.local.md` to be re-rendered.
- The tests of the import record and the import-driven re-render are removed with the code.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
