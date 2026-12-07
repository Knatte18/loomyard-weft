---
round: 1
focus:
  - "internal/planglyph/alphabet.go, the glyph.TypeScript entry: for each field (resignAccepted, resignWay, nameFailureWay, rejectedBodyWay, selfGlyphHolds, interfaceMethod), does it match what quarry v0.6.0 does for TypeScript? Check against quarry's source in the module cache, including interface members, accessors, overloads, nested namespaces and default exports."
  - "internal/planglyph/handle.go, headRenameDeclaration: does swapping the identifier in the old head give a declaration quarry.Name accepts, with the right owner chain, for the TypeScript head forms quarry returns (class, method, interface member, const, accessor)?"
  - "Every reader of Glyph.UnitPath and every branch keyed on the Go alphabet, a self glyph or a directory unit (planglyph, planparser, the test scopers): does each behave correctly for a TypeScript unit that is a file path? Check the change description's claim that all of them were checked."
  - "The quarry pin bump: the record asks this change to read quarry's changes from v0.5.0 to v0.6.0 and adapt to any it finds. Do any changes in that range affect lym's Go, C# or Python paths, or a record lym stores?"
  - "internal/planparser ref parsing and the plan-kind `none`: with glyph_alphabet now set on the typescript row, which checks newly run on TypeScript plans (including plan-language-mismatch and refs to non-TypeScript files or directory self glyphs), and do they behave as the record asks? Does docs/typescript-hub.md, the planparser doc comment and docs/languages.md agree with that behaviour?"
  - "Acceptance criteria for D15: do the alphabet coverage test, the TypeScript glyph chain test (class member and file self glyph resolved through quarry) and the none-kind seeding test hold them, and does internal/planglyph/glyphchain_typescript_test.go follow the rubric's test economy rules?"
  - "_lym/landing/summary.md: does the diff bear out each claim, and are the Merge danger door and blast radius correct for a quarry pin bump and a new row alphabet?"
---

Seeded from the decision record, which is the answer key (there is no plan directory), and a read of the non-test diff.
