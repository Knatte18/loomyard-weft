```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

**Findings**

1. **LOW — D4.** D4 is a decision that changes nothing. It restates how the relay, the outbound hour and the tented budget already behave. That is a Constraint, not a Decision.
   - Evidence: D4's title is "The fallback and the other guards stay as they are", and its body describes existing `sendOne` and `outboundDeadline` behaviour. Its acceptance bullet reads "D4: no new test".
   - Fix: fold the bound-relevant facts into Constraints and drop D4 with its acceptance bullet. The bound clause of D1 already says the other checks still run.

2. **LOW — Auto-mode assumptions.** Two of the three bullets repeat D1 almost word for word, which breaks "say it once".
   - The button bullet repeats D1's "It reads neither the slack button's state…". The unreadable-record bullet repeats D1's "A record that does not read counts as no link".
   - Fix: keep a one-line pointer to D1 for each, or keep only the per-hub bullet.

3. **MEDIUM — Open risks, second bullet (per-hub mail grant).** The writer already settled this choice. It is an auto-pick, a rejected alternative and an assumption. Listing it under Open risks routes it to the parent as if it were an open question. It is no `decision`-class question, since the parent is not needed to settle it, so it is noise there.
   - Evidence: the support log's Rejected alternatives holds "Add a per-hub mail grant…", and Question ledger Q6 is an auto-pick.
   - Fix: drop the bullet from Open risks. Keep the fact in Constraints with its pick, for example "Link mail is delivered to any live hub of the receiving machine; no per-hub grant is added". Keep the reasoning in the support log.

4. **LOW — Notes for the plan writer.** Both notes restate the Decisions.
   - The `SendReady` note repeats D1, which already places the gate on both send paths. The `linkCarriedMachines` note repeats D3's subject.
   - Fix: cut the section, or keep only the symbol names as hints, which the spec allows.

5. **LOW — Goal.** The Goal lists `SendReady`'s four checks, which Constraints and D1 cover again. The Goal could state the outcome and the one blocker.
   - Evidence: the Goal says "the sender must be the hub's or a beam's orch, its slack button must be on, the machine must hold both Slack tokens, and the hub must have its Slack setup."

6. **LOW — Acceptance criteria, D1 reply bullet.** The bullet hedges with "or the bridge table above when the reply reaches the same check". The plan writer cannot tell which test the reviewer expects.
   - Fix: pick one. Both paths call `SendReady`, so the bridge table row covers the gate, and the reply criterion only needs to say it reaches that gate.

7. **LOW — Scope Out, last bullet.** The bullet cites the operator's 2026-12-17 ruling as history. The boundary "the relay stays" is useful, but the date and provenance belong in the support log. Keep the boundary and move the provenance.

Kept after the completeness-before-leanness test:
- The Constraints bullet saying delivery needs no Slack, with its evidence. The plan writer needs it, since it shrinks the entry's second half.
- D1's bound paragraph, which the rubric's attack-surface check requires.

No further tool calls made.
