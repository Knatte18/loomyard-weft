---
round: 2
focus:
  - "In contracts/stencils/gatefix/gatefix-body-darn.md and gatefix-body-card.md, settle whether any instruction still forbids the fixer from writing its reply file, which lives under _lym/kept/gatefix per gatefix-frame-cold.md and wiring.go."
  - "In internal/loomcli/gatefixer.go rowVisitDir and its callers, settle what happens to a fixer record left live under the old .lym/shed/<run>/gatefix directory when a driver restarts on this binary."
  - "In internal/loomcli/wiring.go where fixerRecordsDir is set, settle whether a test fails if the records directory is wired to the scratch directory instead of _lym/kept/gatefix."
  - "In internal/reportengine/landed.go keptRecordsAtTag, settle whether files at gatefix/<visit>/<entry>/ depth appear in the landed listing."
---

Focus targets the places where the records moved into the kept directory.
