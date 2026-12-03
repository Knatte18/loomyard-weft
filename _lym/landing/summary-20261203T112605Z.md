# Cap production Go files at 1000 lines, with a ratchet for longer ones

A production Go file is read whole, so a long one costs every reader that opens it.
41 production Go files under `internal/` and `cmd/` pass 1000 lines today, the longest `internal/fabricengine/destroy.go` at 3365.
This change stops them growing and stops new ones joining them; it splits no file.

## What changes

- `cmd/lym/filelength_test.go` adds a `tier0` guard that counts the lines of every production Go file under `internal/` and `cmd/`.
  A file past 1000 lines fails unless the ratchet in the same file lists it.
  The ratchet holds each of the 41 files with its line count today.
  A listed file fails when it grows past its entry,
  and also when it shrinks below it, reaches the cap, or no longer exists, each failure naming the edit to the list.
  A table test drives the failure rules over in-memory lengths.
- `PATTERN.md` gains `PATTERN-file-length`, with its background in `pattern/PATTERN-file-length.md`.

## Design decisions

- **The ratchet tightens.**
  A listed file that shrinks fails until its entry is lowered to the new count,
  so a file cannot regrow up to a ceiling it once had.
  A change that cuts lines from a listed file therefore also edits the list.
- **The guard runs at landing.**
  It carries `//lym:guard` and `//lym:only parent-align finalize`, as the other whole-tree guards of `cmd/lym` do,
  so a growth fails the landing that brings it rather than each task gate.
- **Scope is `internal/` and `cmd/`.**
  Test files and `testdata` trees are not counted; `tools/` is outside the cap and holds no file over it today.

## Merge danger

**Door:** two-way
**Blast radius:** landing
