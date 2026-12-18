---
round: 1
focus:
  - "internal/gatecli unrunNestedLine, planTierRuns and nestedModuleDirs (#489): under the none scoper, does every way of reaching a nested Go module that is then not run produce the line or a result field? Walk whole runs, explicit targets (at, under and above a module, with pattern forms), --tier, --card, --base, --gate and guard runs, card-verify, tiers whose command takes no {args}, and tiers in a dir other than the root. Does any call print the line for a module that does run, or print it twice?"
  - "internal/gatecli run.go and tiers.go: does a passing or cached-green or farm-placed run still show the unrun-module line, and can a refusal still follow once it has printed, as the commit message says it cannot?"
  - "internal/gatecli nestedmodules.go: under a scoper without Go's extras an unreadable or unparsable go.mod is now dropped without a note. Can that leave a nested module unrun and unmentioned, which the decision record asks to be said? Also check whether other consumers of the nested map or of scope copies (forTier, the green record) see unrunNested as intended."
  - "Wording of the printed line and of internal/gatecli/doc.go: does the named setting (`gate.scoper` set to `go`) match what the record calls `scoper: go` and how the config is really written, and do the doc sentences state what the code does?"
  - "internal/gatecli/farmchoice_test.go (#486): is the race in the fake removed for every interleaving of periodic reads with the failure's read, or only made unlikely by choicePeriod? Does each table case, the refusing one above all, still test what its name and comments say? Does the ten-second context make every wait on a missed event fail, including waits on the redial channel that do not watch ctx?"
  - "internal/planparser/cardpackages_test.go (#488): does the new Rename row go through the changed path, so that it would fail without the fix for extensionless files, and is the fix present on this branch's base for every route by which a card's packages reach go test, including Rename Old sides?"
---

Seeded from the decision record's three fixes and the committed diff's three commits. No finding has been judged yet.
