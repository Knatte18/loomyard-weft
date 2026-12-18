---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/relayengine/answerer.go:209
    summary: The diff's texts claim a raddle agent asks its parent only for approval or a record change, but in parent mode the seat's operator-ban line sends it every question, so the role-keyed route and the orch's role file misdescribe the questions they handle
    fix: "Keep the role-keyed route in answererMaySettle and correct each text that rests on the false premise. (1) internal/relayengine/answerer.go:209-211, the answererMaySettle doc comment: replace the second and third lines with a statement that a raddle agent's question goes to the orch whatever it asks, since its main asks, the split's approval or change and an amendment of the Sketch's record, are the orch's alone. (2) internal/relayengine/doc.go:40-41: say that a raddle agent's question goes straight to the orch because most of what it asks, the split's approval or a change to the Sketch's record, no answerer may settle; drop the claim that it asks only those. (3) docs/overview.md, the two lines after \"leaves the answerer in doubt, or outlasts the deadline.\": the same correction. (4) contracts/orchrole/role-raddle-split.md:12: replace \"is one of two asks\" with wording that it is mostly one of two asks, and add one line that any other question from the raddle agent is answered by the forward's question rules, as an agent's question from any run. (5) _lym/landing/summary.md, Design decisions: drop the sentence \"The agent's rules leave it no other question for its parent.\" and state that a raddle agent's other questions also skip the answerer, as the price of keying on the sender's role."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-raddle-split.md:16
    summary: The role file's second ask covers only a decision the record lacks and names no verb, while the raddle stencil also asks for a board decision that changes the record and for a replaced cut-short or superseded bullet
    fix: "In contracts/orchrole/role-raddle-split.md replace lines 16-17 with: the second ask is for a change to the Sketch's decision record, a decision the Sketch's board entry states that the record lacks or that changes the record, or a replacement for a record bullet that is cut short or superseded; it approves nothing; record a missing or changed decision with `lym loom decision add <slug> --by parent` and a replaced bullet with `lym loom decision replace <slug>`, then answer with `lym creel post --reply <id>`. Evidence for the asks: contracts/stencils/raddle/raddle-template-agent.md:33-34 and :140-141; the verbs are from `lym loom decision --help`. Unverified: whether a Raddle-Write run's record still takes `decision add` at that row rather than `decision rule`; the fixer checks `lym loom decision add --help` before naming it."
---

### [MEDIUM] The texts' premise that a raddle agent asks its parent only two things is false

**Location:** `internal/relayengine/answerer.go:209`, with the same claim at `internal/relayengine/doc.go:40-41`, `docs/overview.md` (the relay paragraph), `contracts/orchrole/role-raddle-split.md:12` and `_lym/landing/summary.md`.

**Issue:** `answererMaySettle` keys on the sender's role.
Its doc comment, the package doc, the overview and the summary justify that by saying a raddle agent asks its parent only to approve or change its split, or to amend the Sketch's record.
That is not what the agent's prompt says.
In parent mode the raddle seat is not interactive (`raddletable.go:144`).
`seatengine/prompt.go:113` therefore renders the parent directive with the operator-ban line.
That line, `contracts/stencils/parent/parent-directive-operator-ban.md:4`, reads: "Put every question you would ask the operator to your parent this way".
So a raddle agent may put a clarifying question to its parent that the run's records answer.
That question now skips the answerer, which is wider than the Goal's "a question the answerer may never settle".
The orch's role file then tells the orch that any raddle question "is one of two asks", so the orch may read a clarification as an approval or record request.
The scope lens raised the route's breadth separately, at LOW; it is folded in here.
The goal's "such as" admits a role-keyed route once the texts state it honestly, so the fix corrects the texts and keeps the code.

### [LOW] The role file's second ask is narrower than the raddle stencil's asks and names no verb

**Location:** `contracts/orchrole/role-raddle-split.md:16`

**Issue:** The file describes the second ask only as a decision the board entry states and the record lacks.
The raddle stencil asks the parent for more:
- a board decision that changes the record (`raddle-template-agent.md:33-34`);
- a replacement for a record bullet that is cut short or superseded (`:140-141`).
"Put the decision into the record" names no verb.
The question forward's own rules (`autonomy-kind-question.md`) name none either.
`autonomy-kind-run-post.md` names `lym loom decision add`, but that stencil does not apply to a question.

## Holistic review

- **Fasit.**
  The Goal asks for two things:
  route a question the answerer may never settle straight to the orch,
  and give the orch one item per question with no run post beside it.
  `answererMaySettle` builds the first, and the test proves the path through the real relay with a shuttle stand-in: the start count stays 5 and `lineOpening` finds exactly one question forward.
  The parent-mode branch in `raddleProposeVerb` and `raddleApproveVerb` builds the second.
  No goal point is left unbuilt.
- **PATTERN fit.**
  - PATTERN-agent-addressing: the relay parses and matches the name only through `agentname`.
  - PATTERN-run-relay: no second path to the orch is added, and the one removed was the parent-mode notice.
  - The orch role file does not branch on level.
- **Commits.**
  The `Root-Cause:` trailer on `e6006232` names the two defects the diff removes.
  The range carries no `Pattern-Departure:` or `Loosened-Check:` trailer.
  The changed parent-mode assertion in `raddleverbs_test.go` reflects the intended behaviour and is tighter, requiring zero notices.
- **Merge danger.**
  `two-way` holds: the diff leaves the `RaddleState` format and every config meaning unchanged, and pushes nothing outward.
  `raddle` covers the verbs, the table, the role file and the relay's raddle branch.
- **Comments and tests.**
  The new comments follow scribe.
  The new relay step and the new approve row extend existing table and broad tests, as the test-economy rule asks.

## Rejected

- None of the code-correctness lens's cases produced a finding, and none was rejected.
- The code-scope lens's LOW finding on the route's breadth is not rejected: it is the same defect as F1, deduplicated into it.
