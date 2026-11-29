---
round: 1
focus:
  - "internal/tierlint/lint.go (Lint) against the walk of TestTierTags_OneTierPerTestFile in cmd/lym/tiertags_test.go: do the two select the same set of test files? Compare skipped directories (underTestdata and whatever scankit skips), nested modules, ignored or untracked files, and renames and path roots as impactset.ChangedPaths returns them. Settle whether the lint can flag a file the guard accepts, or pass a changed file the guard fails."
  - "internal/gatecli (runLints and its callers): with `tiers` listed on the `card` key, does the step run on every path that gates a card (`--card`, a reused tier pass, a card with no impacted packages, an error from tierlint.Lint)? What does it check when listed on a key that runs after the cards are committed, and is accepting it there without notice consistent with what the config, template comment and docs say?"
  - "Every other consumer of a gate key's lint names or of the pattern/comments pair (loomshed.NewVerifyGate, config display and editing, help text, stencils that name `lint-comments` or `lint-pattern`, CLI guard or allow lists): which of them need to know `tiers` or `lint-tiers` and do not?"
  - "pattern/PATTERN-gate-slot.md, the parity list: read the bullets around the added line as rendered and settle whether each continuation sentence still belongs to the pair it describes."
  - "The amended board entry under `## Goal` asks whether cheap source-scan guards should also run in the batch gate, at least over the changed test files. The diff answers with an opt-in lint on the card key that no template key lists. Does the diff deliver that for this repository, are the reasons given for the card key over the batch key borne out by how lint steps and the batch gate run, and are the claims in _lym/landing/summary.md (including Merge danger) true of the code?"
  - "The move of the rule and its fixture table from cmd/lym/tiertags_test.go to internal/tierlint: is any assertion or fixture lost or loosened, and do the new tier1 tests cover the behaviors the diff adds, including Lint's error and parse-failure paths?"
---

Seed focus for round 1, drawn from the board entry, the change description and a first read of the diff.
The entries name places and questions only; none is a finding.
