# Gate fix reply

## Fixed

- `internal/planparser` `TestRefKindScan_RealTreeClean`: `UnparsedGlyph` (`glyphref.go`) called `classifyRef` and compared a `refKind` itself.
  It now goes through `lookup` with a new `gateUnparsedGlyph` policy in `shape.go`, which keeps only glyph-shaped refs, so behaviour is unchanged.
  Committed as `fix: route UnparsedGlyph's ref-shape decision through the ref-shape ledger`.

`lym gate test --gate darn-write` exits 0 after the commit.

## Left

Nothing.
