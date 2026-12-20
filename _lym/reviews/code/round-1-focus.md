---
round: 1
focus:
  - "internal/quarrycli/move.go moveLines: can any accepted or refused move lose or duplicate content, or leave the tree changed after a refusal? Check two spellings of one file (symlink, path forms that filepath.Clean does not unify), destination directory creation ahead of a later refusal, the partial-write path, and the handling of an existing file's mode."
  - "internal/quarrycli/move.go moveSourceOf: does the span quarry resolve reports cover exactly one movable declaration for every kind of glyph it accepts? Check members of grouped const, var and type blocks, specs declaring several names, doc comments, attributes or decorators, and type glyphs; then check the help text and error messages against that behaviour."
  - "internal/quarrycli/move.go argument parsing: are all source and destination forms handled as the help states? Check malformed line suffixes, zero and negative lines, an empty destination, and paths given from a subdirectory of the repository."
  - "internal/linemove cut, insert and Within: do the blank-line, line-break and line-numbering rules in doc.go and the help hold at the edges of a text, for CRLF input, for several neighbouring blank lines, and for an insertion line adjacent to the moved span?"
  - "Tests in internal/linemove and internal/quarrycli/verbs_test.go: does each case check what its name says, and which stated behaviour or refusal in the new code has no case?"
  - "Surfaces naming the new verb (internal/shellguard/rows.go, both edit-directive stencils, internal/editdirective/doc.go, the quarry help, docs/overview.md, pattern/PATTERN-cli-cobra.md): do they agree with each other and with what move does, and is any other listing, description or pinned text of the quarry verbs or the edit rule left stale?"
  - "Repository rules: does a quarry verb that writes files satisfy every pattern/ invariant that applies to CLI modules, file writes and role permissions? Check which roles can now change files through it."
---

Seed focus for round 1, drawn from the diff `69d4e31a1563a95f14ce8e77d8de188fd50aa4a9..HEAD` and the decision record, whose Goal section is its only filled section.
These are places to look, not findings.
