---
round: 1
focus:
  - "internal/relayengine/answerer.go and answerer_test.go: does the new routing send a raddle approval question straight to the orch without the answerer taking it, and do the tests exercise that path rather than a stub?"
  - "internal/loomcli/raddleverbs.go and raddleverbs_test.go: does the orch now get one item per question, with no run post beside it? Check that no path still posts both."
  - "internal/loomengine/raddletable.go and internal/agentname/agentname.go: are the new names and table entries consistent with every call site that reads them?"
  - "contracts/orchrole/*.md, contracts/stencils/autonomy/autonomy-answerer.md, docs/overview.md and relayengine/doc.go: do the contract and doc edits match the code's behaviour, and do they follow the repository's wording and comment conventions?"
  - "The decision record has empty Scope, Decisions and Acceptance sections: judge scope against the Goal's Seen and Idea text, and check that the diff stays inside it."
---

Seed focus from the diff stat and the Goal. No prior round exists.
