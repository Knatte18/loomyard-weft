# Add lym quarry move to move a declaration without retyping it

Agent sessions refuse shell edits, so the only way to move a declaration to another file was to retype it whole with Write or Edit, then quote it whole again to delete it.
For a large block that costs its full text twice in output tokens, and a retype can change the code it was meant to move unchanged.

`lym quarry move <source> <destination>` moves the lines byte for byte:

- `source` is a glyph naming one declaration, such as `internal/planglyph#Validate`, whose lines run from its doc comment to its end as `lym quarry resolve` reports them, or `path:start-end`, a 1-based inclusive line span.
- `destination` is `path`, where the block goes after the last line, with the file created when missing, or `path:line`, where it goes before that line.
  A destination in the source's own file moves the block within it, with `line` counted before the move.

A blank line sets the block off from each new neighbour, and the gap it leaves closes to at most one blank line.
Package clauses, imports and file headers are left alone for a follow-up edit.
A refused move leaves both files as they were.
The answer is a JSON envelope naming the source file, the moved span and the destination.

The shell guard's edit rule, which the shell-edit and python refusals and the system prompt carry, and both engines' edit directive, which every spawned role's prompt carries, now name the verb.

Closes #525

## Design decisions

- The verb lives under `quarry`, because quarry already resolves a glyph to its file and line span, so naming a declaration by glyph comes free.
  It is quarry's first verb that writes: the module's help and `docs/overview.md` call it out as no query.
- The line splicing is a new pure package, `internal/linemove`, with no I/O, and its blank-line rules are table-tested there.
  `quarrycli` only resolves the source, reads and writes the files, and is covered by one table test of the file rewrites.
  `PATTERN-cli-cobra`'s package-naming deviation for `quarrycli` now lists `internal/linemove`.
- The source is read as `path:start-end` when it has that form and as a glyph otherwise, so the verb classifies no glyph spelling itself; quarry rejects a malformed one.
- Every read and write goes through an `os.Root` on the worktree, so a path outside it is refused.
- Across files the destination is written before the source, so a failed second write leaves the block in both files, never in neither.
- An added blank line takes the line-break style of its neighbour, so a CRLF file stays CRLF.
- The verb moves quarry's reported span as given; for a Rust attribute or TypeScript decorator outside that span, check the span with `lym quarry resolve` first, or move by `path:start-end`.

## To check by hand

- Run `lym quarry move` on a real declaration in a Go package and build the package afterwards.

## Merge danger

**Door:** two-way
**Blast radius:** quarry
