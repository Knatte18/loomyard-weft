---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/raddleverbs.go:285
    summary: The help texts and overview say the waiting notice goes out when the operator approves, which reads as posted on approval, while it goes out before approval in interactive mode
    fix: "In internal/loomcli/raddleverbs.go, raddle-propose's long help (line 285), replace `When the operator approves, it also posts` with `In interactive mode, where the operator approves, it also posts`. In raddle-approve's long help (line 301), replace `posted its waiting notice when the operator approves` with `posted its waiting notice in interactive mode, where the operator approves`. In docs/overview.md:1530, replace `posts its waiting notice only when the operator approves` with `posts its waiting notice only in interactive mode, where the operator approves`."
---

### [LOW] The notice's mode condition reads as a time

**Location:** `internal/loomcli/raddleverbs.go:285`, `internal/loomcli/raddleverbs.go:301`, `docs/overview.md:1530`

**Issue:** `raddleProposeVerb` posts the waiting notice on a pass when the session's mode is not parent mode, before anyone approves.
The texts say this happens "when the operator approves", which a reader can take to mean the notice goes out at the moment of approval.
The phrase is meant to name the mode where the operator is the approver.
The verb's own doc comment states the condition correctly ("tells the parent orch that the operator's approval is awaited").

## Rejected

- code-scope, LOW scope at `internal/relayengine/answerer.go:212`, that the guard covers only raddle senders while the Goal's Idea is general: the Idea names a question the answerer "may never settle", and its example is the raddle approval. The red-first record request the lens cites can sometimes be settled from the record, and when it cannot, the answerer's existing rule for a design choice the record leaves open hands it on. It is not a question the answerer may never settle, and the summary's Design decisions section says the relay keys on the raddle sender's role.
- code-affected-set, LOW consistency at `internal/testkit/envkit/envkit.go:412`, the literal `"raddle"` role in the test kit: that line predates the diff, which neither touches it nor changes the value. Before the diff the role already had its module constant, `loomengine.raddleRole`, so the duplicate is no new break of PATTERN-agent-addressing that this diff caused.
