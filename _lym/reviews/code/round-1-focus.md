---
round: 1
focus:
  - "contracts/stencils/loom/loom-fragment-timed-host.md, the fallback sentence: check it against internal/gatecli (farmroute.go, farmchoice.go, farmdoc.go, doc.go). Which cases make a `--host farm` run print `host local`, do they all show that no farm serves the package, and do times already taken in the comparison stay comparable once the other calls switch to local?"
  - "Same fragment against the gate's real behaviour: does the summary line name the host in the quoted form, and can an agent or the orch tell before the first call whether a farm peer's scoper serves the package's language?"
  - "Scope: the record asks that any other shipped instruction text naming `--host local` or ruling on timed or measurement calls gets the same rule. Search all of contracts/ (stencils, orchrole, skills and other shipped text) and text composed in Go for such places the diff did not touch, including ones that speak of timing without the flag."
  - "Scope: check that both the orch's own reply (contracts/orchrole/role-run-calls.md) and the autonomy answerer's reply name the host under the same rule. The orch role restates the rule in its own words: does it agree with the fragment, including the fallback case, and could it include or point to the fragment instead?"
  - "internal/autonomyengine/answerer.go and the other readers of the three including stencils: is `{{template \"loom-fragment-timed-host\"}}` expanded on every path that reads them (stencil overrides in stencilsDir, previews, launch validation, every engine), and does a test cover the answerer's composed prompt containing the rule?"
---

Seed for round 1. The diff is small, so the open questions are whether the fragment's claims match what the gate does, and whether every text the record covers now carries the rule.
