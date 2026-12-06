```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and the support log, looking for content to move or cut.

1. **LOW: Goal.** The bullet list that maps each seen call to D6–D11 repeats what the Decisions already say.
   Evidence: every bullet names the seat and the decision id, and each decision restates its seen case in its Rationale.
   Fix: keep the two Goal paragraphs and cut the list. Coverage per seen item is already pinned by each decision's Rationale, and the board-scope check reads the Decisions.

2. **LOW: Scope "In".** Most of the In list restates where each decision lands, such as the stencils, the role files, the tidy and triage stencils and the glossary.
   Evidence: D4, D5, D7, D8, D9 and D13 each name those same files.
   Fix: shrink In to the new package and the reroute. Keep Out, which carries real exclusions.

3. **LOW: Auto-mode assumptions.** Three of its four bullets repeat other sections:
   - "piecer… stay in dobbyengine" repeats Scope Out and D1's rationale;
   - the halts widening repeats Open risks bullet 1;
   - the answerer-versus-piecer choice belongs in the support log's Rejected alternatives, where it already is.

   Fix: keep the halts assumption once, here or in Open risks, and cut the rest.

4. **LOW: Constraints.** The lines for `PATTERN-file-length`, `PATTERN-test-only-code` and `PATTERN-child-processes` restate repo-wide rules that bind every change anyway. They carry no requirement specific to this design.
   Fix: cut them. Keep the PATTERN lines that pin a design choice (autonomy-table, agent-addressing, stencil-ownership, shuttle seam, config keys) and the three facts.

5. **MEDIUM: Open risks bullet 3, the question chase.** This defers a fact the design rests on: whether creel's chase and the knock-off after a chase follow a question addressed to a program receiver.
   That fact is researchable from `internal/creelengine/chase.go` and `GoClient.OpenQuestions`. The rubric calls this a "deferred research question".
   Fix: research it and record the answer in Constraints, plus a Decision bullet on how the chase follows the module. Then drop the risk line.

6. **MEDIUM: Notes for the plan writer, bullet 1.** "The driver's halt-notice post… resolve[s] through it" is a claim about existing code that was not verified.
   `orchroute`'s doc says only "A post to the caller's parent and a hold notice both use it". Whether `orchcli.NotifyParent` reaches `Asker` was never checked.
   D3 also leans on this, since it says the reroute "covers… the driver's halt notices".
   Fix: verify the claim, or say in D3 which post paths must be routed through `Asker` if they are not already.

7. **LOW: Rationales that add nothing.** D5's "this is the entry's idea" and D13's "the design adds two terms…" restate the decision itself.
   Fix: cut them, or keep only D5's second sentence.

8. **LOW: the Acceptance criterion for D6.** Its nested "removed" and "stay" lists sit under a bullet that is broken by blank lines. Under the spec, a blank line ends a bullet, so the trailing "(D6)" may not be read as part of that bullet. The id check could then miss D6.
   Evidence: the spec says "A bullet runs on through the lines after it up to a blank line". D6 is still named in the stopclass criterion, so coverage holds, but the bullet is fragile.
   Fix: drop the blank lines, or flatten the bullet to one paragraph.

9. **LOW: the support log's Interview Turn 2.** It records only that every question was auto-picked, with no content.
   It could fold into the Question ledger's header. This is harmless.

No further tool calls were made.
