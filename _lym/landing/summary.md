# Add lym quarry move to move a declaration without retyping it

Agent sessions refuse shell edits, so moving a declaration to another file meant retyping it whole and then quoting it whole again to delete it.
For a large block that costs its full text twice in output tokens, and a retype can change code it was meant to move unchanged.

`lym quarry move <source> <destination>` moves the lines byte for byte:

- `source` is a glyph naming one declaration, such as `internal/planglyph#Validate`, or `path:start-end`, a 1-based inclusive line span.
  A glyph's lines run from its doc comment to its end as `lym quarry resolve` reports them.
- `destination` is `path`, where the block goes after the last line, with the file created when missing, or `path:line`, where it goes before that line.
  A destination in the source's own file moves the block within it, with `line` counted before the move.

A blank line sets the block off from each new neighbour, and the gap it leaves closes to at most one blank line.
Package clauses, imports and file headers are left for a follow-up edit.
A glyph naming a member of a grouped declaration, one name of a multi-name declaration, or a declaration sharing a line with another is refused, and that code moves by `path:start-end`.
A refused move leaves both files as they were.
The answer is a JSON envelope naming the source file, the moved span and the destination.

A read-only session still runs quarry's queries and its probe, and is refused `move`.
The shell guard's edit rule, in its shell-edit and python refusals and in the system prompt, now names the verb.
So does the edit directive of both engines, which every spawned role's prompt carries.

Closes #525

## Design decisions

- The verb lives under `quarry`, which already resolves a glyph to its file and line span.
  It is quarry's first verb that writes, and the module's help and `docs/overview.md` say it is no query.
- The line splicing is a new package with no I/O, `internal/linemove`, where the blank-line rules are table-tested.
  `PATTERN-cli-cobra`'s package-naming deviation for `quarrycli` now lists it.
- A source in the `path:start-end` form is read as a line span, and any other source as a glyph, which quarry rejects when malformed.
- Every write goes through an `os.Root` on the worktree, so a path outside it is refused.
- Each file is replaced through a temporary sibling and a rename.
  It keeps its permissions, a symbolic link stays a link, a write-protected file is refused, and so is a link to a missing file.
- Across files the destination is written before the source, so a failed second write leaves the block in both files, never in neither.
- An added line break takes the style of the text around it, so a CRLF file stays CRLF.

## To check by hand

- A glyph naming part of a grouped or multi-name declaration must not move a fragment:
  read `checkStandalone` and `sharesLines` in `internal/quarrycli/move.go`.
- Two spellings of one file must not lose the block: read `sameFile` in `internal/quarrycli/move.go`.
  It was run on Linux only, not on a case-insensitive filesystem.
- A self glyph such as `internal/linemove#` must be refused without a panic:
  read `moveSourceOf` in `internal/quarrycli/move.go`.
- No test covers the refusal of a write-protected file.
- Run `lym quarry move` on a real declaration in a Go package and build the package afterwards.

## Merge danger

**Door:** two-way
**Blast radius:** roles
