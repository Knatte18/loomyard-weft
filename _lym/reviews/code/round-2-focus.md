---
round: 2
focus:
  - "internal/beamcli/dobbyintake_realgithub_test.go, the `boardengine.ImportRequest` literal of the record step: does the import of the pinned issue succeed against a real board, and does the test reach and pass its after-record comparison, given the issue carries no GitHub labels?"
  - "internal/beamcli/dobbyintake_realgithub_test.go, the expected trust verdict of the pinned issue: does it derive from a literal author and the token's login, not from the authors the read returns or production's trust formula, and is no copy of a helper from internal/hubissues left in the file (PATTERN-test-isolation)?"
  - "internal/beamcli/dobbyintake_realgithub_test.go, the board write through ImportIssue: is boardkit.InstallReplay(t) called before it, as the sibling board-writing tests of internal/beamcli do, and does the write path reach the Bolt replayers correctly in a tier4 binary where those siblings skip?"
---

Each entry names a site and the question to settle; the reviewer judges the committed diff as usual.
