---
round: 1
focus:
  - "internal/gatecli/cardfixer.go `earlierCommitList`: settle whether `fabricengine.ReadOrigin` and `BeamLineCommits` return the task branch's commits beyond its parent branch in oldest-first order, as the card body's 'oldest first' claims, and whether the read-failure path leaves the fixer able to start."
  - "contracts/stencils/gatefix/gatefix-body-card.md and gatefix-fragment-stale-allowlist.md: settle whether the wording matches the board entry's two asks, update a moved allowlist entry over changing behaviour, or report the choice, and whether the 'change neither, leave the failure' branch conflicts with the fixer's other rules (reply file, clean worktree, gate rerun)."
  - "Fragment inclusion: the fragment goes into the card, darn, weaver and webster verify-fix bodies. Settle whether any other cold fixer body that changes code lacks it, and whether the fragment's marker-free declaration and the markers_test and registry entries agree with how the stencil engine resolves `{{template}}` includes."
  - "Parity and render paths: settle whether every producer that renders `gatefix-body-card` (internal/shuttleparity/producers_test.go, the gatefixer spec builders) now fills `earlier_commits`, and whether `stencil.FillOptional` rejects the value 'none' or the unreadable-list text."
  - "Test economy of `TestRenderEarlierCommits` and the new prompt assertions in cardfixer_test.go: settle whether they duplicate an existing test's coverage or assert static stencil prose."
  - "Comments and docs: settle whether the `internal/gatecli/doc.go` addition and the new doc comments name the tooling in a repository document, and whether the `Root-Cause:` trailer names the defect the diff removes."
---

Seed focus for round 1. Each entry names a place to look and a question to settle, and states no verdict.
