---
round: 1
focus:
  - "docs/research/farm-dotnet-live-trial.md, Runs table and run-cap paragraph: do the runs listed stay inside the cap the decision record's two added entries set (tier0 runs before the tier2 entry, then tier2 farm cold, farm warm, one local, no other rerun), and does the prose tally of runs match the table's rows?"
  - "Result item 1: does `farmRoute` in internal/gatecli/farmroute.go refuse the farm to a `shared_build` tier whatever `--host` says, and does the gate print no notice, as the study claims? Check the code, not the study's account."
  - "Result item 2 and the Permission denied paragraph: does the study claim a cause (tar mode kept, unpack applies it) beyond what it measured, given it says the cause was not traced?"
  - "Figures quoted in the study and in _lym/landing/summary.md (13 packages, 2.14 s, 0.0009 s, 138 of 138, 18.7 s, 2.4 s, 1.8 s): do the two documents agree with each other, and does the summary claim anything the diff does not bear out?"
  - "docs/research/README.md entry and the report preamble: do they follow the preamble rules the README states (fields, status open, outcome wording, entry ends with the outcome) and the `commit` field meaning?"
  - "Merge danger section of the change description: is the Door and Blast radius call right for a diff that adds two docs and no code?"
  - "Names of the tooling: does the added study name the tooling that wrote it (darn, the writer, the decision record, orch) as other than its own subject, beyond the preamble's `by` field the README prescribes?"
---

Diff is two docs files, no code and no tests, so the test-economy, loosened-check and root-cause bullets have nothing to check.
