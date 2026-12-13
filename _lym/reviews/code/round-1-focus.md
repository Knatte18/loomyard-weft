---
round: 1
focus:
  - "internal/reportengine/costsplit.go addRun and sessionParts against fillFromTranscripts in internal/shedadapters/sessionusage.go: for a multi-model session whose top-level cost_usd is null while some models entries are priced, what dollars and unpriced count does each split give, and do CostShare's comment, the ComputeCost comment, reportengine/doc.go and the `report cost` help all describe that behaviour?"
  - "internal/reportcli/cost.go help text: does what it says about runs and sessions of unknown cost read consistently between the cell paragraph and the new split paragraph, given that the two can total different dollars over the same window and that mean cost per run divides by runs whose sessions may be unpriced?"
  - "What can the model and role fields hold in a real usage record (transcript model ids, the spawn's model name on the fallback path, zero-token entries in the models list, an empty role), and do by_model, by_role_model, their Runs counts and their means stay meaningful for each?"
  - "internal/reportengine/cost.go: which skips in the tag loop come before split.addRun, and do the split's runs and window match what the decision record asks, `--since` included, for runs that the cells treat specially (unsized, unknown cost, no sessions)?"
  - "Test economy and coverage: which parts of the change (the JSON envelope keys in reportcli, the three markdown tables, the `--since` window, a window with no known spend) does a test check, and is any of the unchecked ones likely to break unnoticed?"
---

Seed focus for round 1, from a read of the branch diff against the decision record.
The record's decision that forks count under their parent session's role is settled and is not a question here.
