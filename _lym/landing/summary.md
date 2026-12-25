# Read archived runs on a hub anchored in a subdirectory

On a hub whose anchor is below its repository root, such as `dotnet/`, the reports over landed runs found nothing:
`lym report cost` left every run out, `lym report timing` read 0 runs,
and `lym report landed` marked every run "not landed" and extracted nothing.
The records were in the archive tags under `<anchor>/_lym/`, but they were read as if `_lym/` were at the tree's root.

## What changes

- A new reader, `fabricengine.AnchoredRecords`, reads the records repository at a revision by paths relative to that revision's anchor.
  The `lym report` verbs that read archived records, the fixer tallies of `lym gate report` and `tools/tokencount` read through it.
- `tools/retro/retro.sh` reads usage, shed and review records under the shallowest `_lym` directory of the tag's tree.
  It also handles an anchor directory whose name holds a space or a non-ASCII letter.
- `reportengine.Reader` no longer carries the blame methods; they moved to `CodeReader`, which only the code repository needs.
- Comments that called these record paths "tree-relative" now say "anchor-relative".
- The C# run trial note and its index entry record this fault as acted on.

## Design decisions

- The anchor is taken per revision, from the marker that revision's tree commits, not from the hub's current anchor.
  A tree without a marker is read under the hub's anchor, or at its root when only the root holds a `_lym` directory.
- Paths in report output, such as a finding's file or the kept records of a landed run, are relative to the anchor.
- `AnchoredRecords.Log` applies a path prefix under the tip's anchor, so it finds no commit made under another anchor.
- `retro.sh` does not read the anchor marker: it picks the directory by depth.

## Tests

The `reportcli` integration tests now run on a hub anchored in a subdirectory and add cases for the cost and landed reports.
The `tokencount` and `retro.sh` tests cover an anchored records tree too.

## To check by hand

- `tools/retro/retro.sh` read an archive tag's records at the tree's root, so it found none for a tag anchored in a subdirectory.
  It now searches for the `_lym` directory; check that lookup.
- No test was added for the root fallback of a tree without an anchor marker,
  in `AnchoredRecords.unmarkedAnchor` (`internal/fabricengine/anchoredrecords.go`).

## Merge danger

**Door:** two-way
**Blast radius:** reports
