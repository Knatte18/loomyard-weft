---
round: 1
focus:
  - "internal/gatecli/farmroute.go runFarm: failOnCarriedToolSkips runs on every passing farm attempt with no rerun cause. Settle whether it applies only to an upkeep call with no --host, as the goal ties it to the upkeep farm pass, or whether it also fails a tier run whose skips farmRerunCause would otherwise rerun or leave."
  - "internal/gatecli/farmroute.go failOnCarriedToolSkips: it fails the run from the pass's own record and then calls checkBudget and rerunOnFarm on the changed result. Settle whether a result turned to exit 1 and outcome failed still goes through the budget re-run and the report correctly, and whether the record fields it sets (ExitCode, Outcome, causes, log) match what a farm-failed result carries elsewhere."
  - "internal/gatecli/counters.go skippedProgram and missingProgramPatterns: settle whether the three patterns read the program name out of every reason missingToolSkip matches, and whether a reason that matches missingToolSkip but names a different or no program is wrongly failed or wrongly left standing."
  - "internal/gatecli/farmroute.go farmPrograms and internal/farmwire/dependency.go Program: the goal says no language is named in code and the list comes from the farm or a config key. Settle whether the programs map in farmwire and the farmLanguage(cfg.Scoper) use meet that, and whether an empty Program for the hub language puts an empty string in the list."
  - "Scope against the decision record's added entry: it asks to run the named upkeep call on the farm once and to give the three .NET farm tests a pass or a skip that names why a nested test farm cannot start. Settle whether the diff carries any such skip or change to those tests, and what the commit messages and change description claim about that proof."
  - "internal/gatecli/farmroute_test.go TestFailOnCarriedToolSkips: settle whether its rows cover only the fail path and the program reading, check them against Test economy for a duplicate of TestFarmRerunCause, and check that the expected exit and line values are literals not computed by the code under test."
  - "docs/gate-farm.md, internal/gatecli/farmdoc.go and the tidy-upkeep stencil line: settle whether the added wording matches what the code does, names no tooling, and whether the new stencil bullet about a bug note fits the code path that produces the failing line."
---

Seed focus from reading the decision record and the review-range diff once; no finding is pre-judged.
