# Cap production Go files at 1000 lines, with a ratchet for longer ones

A production Go file under `internal/` or `cmd/` may now hold at most 1000 lines.
An agent reads a file whole, so a long file costs every run that touches it.
This change adds the check and splits no file.
Splitting the files already over the cap is later work.

The rule is the new `PATTERN-file-length`, listed in `PATTERN.md` with its background in `pattern/PATTERN-file-length.md`.
`cmd/lym/filelength_test.go` enforces it.

## What a contributor sees

The files already over the cap are listed with their line counts in `fileLengthRatchet`.
The guard fails, naming the file and the fix, when:

- an unlisted file passes 1000 lines;
- a listed file grows past its entry;
- a listed file shrinks but stays over the cap, until its entry is lowered to the new count;
- a listed file reaches the cap or less, or is gone, until its entry is removed.

## Design decisions

- An entry must equal its file's current length, so lines cut from a listed file cannot be added back without raising the entry.
- Test files, files under `testdata` and Go files outside `internal/` and `cmd/` are not counted.
- The guard runs at landing (`//lym:only parent-align finalize`), like the other whole-repository guards in `cmd/lym`.
  A break therefore shows up when the change that brings it lands.
- The guard cannot tell a newly added ratchet entry from an original one.
  A new long file with its own entry passes, so review has to keep the list closed.
- A change that shrinks or removes a listed file also has to edit its entry in `cmd/lym/filelength_test.go`.

## Merge danger

**Door:** two-way
**Blast radius:** landing
