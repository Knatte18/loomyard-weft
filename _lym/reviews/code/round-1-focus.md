---
round: 1
focus:
  - "internal/planglyph/index.go: read NewSlottedIndex's body and whole doc comment together. Settle whether each statement carried over from the removed NewIndex (the forwarding, the matcher, which validations run the card-fabric-reference check) and each slot, progress and nil-argument statement is true of the code."
  - "Test callers moved to NewSlottedIndex with nil slots, empty waitDir and nil progress: settle whether that builds the same loader and behaviour the removed NewIndex gave, in every build tier, including whether an untagged test now spawns go list where it did not before."
  - "internal/planglyph test files and typesload.go: defaultTypesLoader moved to testmain_test.go and tests now build the index struct directly. Settle whether every test, tagged ones included, still gets the loader it got before and still checks what its name says, whether the new declaration's comment is accurate, and whether this follows pattern/PATTERN-test-only-code.md and pattern/PATTERN-test-stand-ins.md."
  - "Mentions left stale by the removal: search comments, docs, test allowlist reasons and PATTERN files for NewIndex, defaultTypesLoader and wording about an unslotted or exported-gate loader. Settle which describe the current code and which are past records."
  - "_lym/landing/summary.md: check its claims against the diff and the code, and check the Door and Blast radius calls for removing an exported production constructor."
---
