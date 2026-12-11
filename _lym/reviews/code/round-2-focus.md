---
round: 2
focus:
  - "internal/batcher/estimate_test.go, TestPeakContext subtest `a code symbol the plan's language cannot parse is read as no file`: does it fail on the code before the fix? The old code opened the symbol `src/Core#Casing.Configure(...)` as a path under the DiskSizes root. Is that open made to reach the overlong component, so it fails with `file name too long`, rather than stopping at a missing parent directory with ENOENT, which diskSizes.Lines reads as an absent file?"
  - "internal/planparser/targetdirs.go: do RefFile, RefScope, targetDir and seedByPath, which all build on refUnit, agree on how they treat a ref that the plan's language cannot parse (UnparsedGlyph)? Does any of them still read such a ref as a file path or a directory?"
  - "internal/weaverengine/run.go clipBytes: can the head and tail rune-boundary loops index outside text on invalid UTF-8, such as a run of continuation bytes at the end?"
  - "internal/batcher/dag.go, the edge added for cards with an unparsed glyph ref (`unparsed[i] || unparsed[j]`): does the change, and its commit's Root-Cause and change description, accurately state which dependencies issue #440's ordering guarantee covers and which it leaves uncovered?"
---

The focus covers the round-1 gating test gap, the refUnit contract split, the clipBytes bounds, and how accurately the issue #440 coverage is described.
