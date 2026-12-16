# PATTERN.md must lie at the anchor, not in the repository root

`pattern-at-anchor` · Task · enhancement, webster, burler, loom · running · Code-Burler-Review

Imported from [issue #476](https://github.com/Knatte18/loomyard/issues/476).

## What was seen

On a hub whose anchor is a subfolder, `PATTERN.md` and `pattern/` are read from the repository root only.

- `internal/pattern/pattern.go` joins the worktree root with the file name,
  and its `doc.go` says that `Directive` and `File` take that root, never the anchor path.
- `internal/patternlint/lint.go`, the plan checks, webster, weaver and the bouncer read the root too.

Everything else lym keeps in a worktree lies at the anchor: `CLAUDE.local.md`, `AGENTS.override.md`, `.claude/`, `.lym` and `_lym`.

## Expected behaviour

- `PATTERN.md` and `pattern/` lie at the anchor, as everything else does, and lym reads them there.
- A repository that has them in the root keeps working until they are moved: read the anchor first, then the root.
- lym never creates a file of its own outside the anchor.

## Sweep

The operator's rule is that everything lym keeps or reads in a worktree lies at the anchor, never in the repository root.
Beside `PATTERN.md` and `pattern/`, find every other path lym reads or writes at the worktree root instead of the anchor,
and move it to the anchor the same way: anchor first, the root as a fallback until the repository has moved.

## Workaround

None: with the file moved to the anchor today, lym acts as if the repository had no PATTERN entries.
