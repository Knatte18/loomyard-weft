---
round: 2
focus:
  - "internal/planparser/targetdirs.go CardPackages: does the drop of a removed-from directory apply only when every target the cards place in that directory is a removal (Delete ref, Move source, Rename old side)? Settle whether a directory that a Create, Edit, Extends or Rename-new target also names, and that is absent, still reaches go test."
  - "internal/planparser/targetdirs.go CardPackages drop condition: does it decide on whether the directory still directly holds a .go file, and not on whether the directory exists? Settle what happens to a directory kept alive by testdata or a non-Go file, and whether isDir is gone with no remaining caller."
  - "Doc comment at internal/planparser/targetdirs.go (CardPackages), internal/gatecli/doc.go and _lym/landing/summary.md: do their sentences on the drop rules agree with the code after the round's fixes?"
  - "internal/planparser/cardpackages_test.go TestCardPackages: does each new or changed row test what its name says, including a row where a card deletes one file in a directory and creates another there?"
---
