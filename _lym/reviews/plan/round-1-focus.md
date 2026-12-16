---
round: 1
focus:
  - "Cards 13-16 (moves and deletes): read each moved or deleted package and test file whole; does every test and exported/unexported member land somewhere reachable, and does card 16 delete only names no remaining reader uses (grep the repo)?"
  - "Cards 4-9 and 22 against decision `module-layout`: are `internal` owners reachable from the packages that use them, including tests of unexported members after the moves?"
  - "Cards 4, 8, 15 against decision `versions-and-go-sum`: do the claimed versions match the root go.mod, and is the go.mod guard (card 2) consistent with what those cards add?"
  - "Cards 17-20 against decision `which-nested-modules-count`: read impactset, the gate and the farm code; do the claims about who reads NestedModules and which input reaches each refusal hold?"
  - "Cards 3, 21-25: each repository-wide scan or guard intent needs a named search proving its targets complete; run it and name instances outside the card targets."
  - "Fidelity: compare every Decision and Constraint in `_lym/discussion/decision-record.md` with the cards, and look for cards whose scope the record does not license."
  - "Card order and `After:` across groups (module 1-10, moves 11-16, gate 17-20, scans 21-25), and the tier0 estimate stated per card against the 60 second budget."
  - "Edit cards: member glyphs listed where Intent names symbols, and the re-sign arrow where signatures change (for example the handed-in state/temp arguments in card 11)."
  - "Whether any card writes a hub-wide or creel config, or a card's verify line names a raw test command."
---

Seed focus set from the overview only; the cards were not read in depth.
