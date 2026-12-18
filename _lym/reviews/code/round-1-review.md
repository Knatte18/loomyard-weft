---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/orchrole/role-raddle-split.md:12
    summary: "The orch's raddle file calls every raddle agent's question an approval ask that carries the split, but the raddle agent's rules also have it ask its parent to put a later decision into the Sketch's record, in either mode"
    fix: "In contracts/orchrole/role-raddle-split.md, replace lines 12-13 so the paragraph says a question from a raddle agent is one of two asks. The first is its ask for your approval, which names the proposal file and carries the split; it reaches you once, as the agent's own mail or quoted in a `[relay] question` forward, with no notice beside it. The second asks you to put into the Sketch's decision record a decision that the Sketch's board entry states and the record lacks, and it approves nothing. Keep the approval steps that follow, but say they apply only to the first ask. Leave the line in contracts/orchrole/orch-role.md:44 as it is, because both asks belong to this file."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/answerer.go:196
    summary: offerAnswerer's raddle-role guard runs before its check for an answerer already holding the question, so a raddle question an older binary gave an answerer can also be forwarded directly after an upgrade
    fix: "In internal/relayengine/answerer.go, offerAnswerer, move the `if !answererMaySettle(item.Sender) { return false }` block below the `record.Answerers[item.ID]` lookup, so that the readRecord call and the `answering` check run first. A question an answerer already holds then still reports true, and the guard stops only new starts. Unverified: the existing TestRelay_AnswersAQuestionAtEveryLevel raddle block still passes, which it should, since that question has no answerer entry."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:44
    summary: "The orch texts name a raddle sender only as `<shortname>:<slug>:raddle`, but reed can number the strand as raddle-2, and the relay routes that strand's questions to the orch too"
    fix: "In contracts/orchrole/orch-role.md:44 and contracts/orchrole/role-raddle-split.md:12, name the sender as `<shortname>:<slug>:raddle` or a numbered `<shortname>:<slug>:raddle-<n>`, matching agentname.MatchesRole, which internal/relayengine/answerer.go:214 uses."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description's blast radius names only relay, but the diff also changes the loom raddle verbs: parent-mode raddle-propose stops posting its notice and raddle-approve stops requiring one"
    fix: "In _lym/landing/summary.md, under `## Merge danger`, change the line `**Blast radius:** relay` to `**Blast radius:** raddle`. Both the relay's new route and the verb changes affect only raddle runs and their agents. Leave the `**Door:** two-way` line as it is."
---

### [MEDIUM] The orch's raddle file reads every raddle question as an approval ask

**Location:** contracts/orchrole/role-raddle-split.md:12

**Issue:** The new orch-role index line (orch-role.md:44) sends the orch to `role-raddle-split.md` on any question from a raddle agent.
That file now says such a question "is its ask for your approval, and it carries the split", and tells the orch to read the proposal at the path the ask names.
`raddle-template-agent.md` Step 1 also tells the raddle agent, in every mode, to ask its parent to put a later decision from the Sketch's board entry into the record before approval.
`answerer.go:210` and `relayengine/doc.go:41` both name that second ask, so the code's docs and the orch's file disagree.
Before this change such an ask reached the orch as a plain question.
Now the orch opens a file that frames it as a split approval, names no proposal path for it, and gives no rule for it.
In interactive mode, a raddle question to the parent is never an approval ask, so this ask is the only kind the orch sees there.

### [LOW] The raddle guard runs ahead of the check for an answerer already on the question

**Location:** internal/relayengine/answerer.go:196

**Issue:** `offerAnswerer` returns false for a raddle sender before it looks up `record.Answerers[item.ID]`.
Suppose an older binary started an answerer on a raddle question and that tick's `markSent` failed, so the message is not in the sent list (`mailbox.go:243`).
After an upgrade, the next tick forwards the question directly while the old answerer still runs.
When that answerer hands the question on, the orch gets it a second time.
That double item is the defect this task removes.
The window is narrow: it needs a binary upgrade and a failed record write.

### [LOW] The orch texts name no numbered raddle strand

**Location:** contracts/orchrole/orch-role.md:44

**Issue:** `reedengine/strand.go:258` names strands through `agentname.NumberRole`, so a raddle agent can be `<shortname>:<slug>:raddle-2`.
`answererMaySettle` routes that strand's questions to the orch through `MatchesRole`.
The orch's trigger line and `role-raddle-split.md:12` name only the bare `raddle` role, so the orch may not open its file for a numbered sender.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** `**Blast radius:** relay` covers the answerer route, but the diff also changes `raddleProposeVerb` and `raddleApproveVerb` in `internal/loomcli/raddleverbs.go`.
A defect there breaks a parent-mode raddle run's approval, which is not the relay.

## Rejected

- None of the lenses' findings were rejected.
  The scope lens found no finding: every change traces to the Goal's two points or is forced by one that does, and I agree.

## Holistic notes

- Against the fasit, the diff does both things the Goal's Idea asks for.
  Raddle questions skip the answerer (`answerer.go:196`), and parent-mode `raddle-propose` posts no notice, so the orch gets one item per approval question.
  The relay test drives the real `handleMessage` → `offerAnswerer` → `dispatch` path, not a stub.
- `Root-Cause:` names both causes the diff removes.
  The commit carries no `Pattern-Departure:` trailer, and no PATTERN change is declared.
- Merge danger: the `two-way` door holds.
  No record or board format changes, no config meaning changes, nothing is deleted or pushed;
  `NoticeSession` keeps its meaning and stays 0 in parent mode.
