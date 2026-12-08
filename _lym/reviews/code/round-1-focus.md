---
round: 1
focus:
  - "internal/raddleparser/check.go costLines and partCount: does runCountPattern accept only a statement of the proposal's own run count, or can a cost line pass cost-runs on an unrelated figure such as the next-best split's count, a count inside a word, or a `1 run` stated for a multi-part split?"
  - "raddle-approve and Raddle-File in internal/loomcli and internal/loomshed: does a proposal written before this change, proposed but not yet approved, now fail cost-runs at raddle-approve, and does the summary's claim that an older approved proposal still files hold for every path that runs Check with Filing false?"
  - "contracts/stencils/raddle/raddle-template-agent.md: do the new bullets (at most three parts, series merge, mechanical work as one part sized by its tool) contradict the kept rule that a darn part past 2,000 changed lines or about eight packages is cut into chained darns, and does the stencil say which rule wins when chained darns would pass three parts?"
  - "Package size: the stencil now counts a tool's own lines and hand edits, never the lines a tool moves or writes; does contracts/specs/raddle-proposal-spec.md's definition of `size` and of darn-over-size still agree, or does the spec still count moved lines?"
  - "Board entry item (3): it asks the proposal to state the run count and the per-run overhead; does the diff carry the overhead into the spec and stencil wording such that the approver sees it, and is leaving it unchecked consistent with the entry?"
  - "Board entry item (4): a default upper bound raised only with a stated reason; is a hard-coded partsBound of three, with parts_reason as the raise, what the entry licenses, and does the orch-role approval text tell the approver to weigh parts_reason?"
  - "Test economy in internal/raddleparser/check_test.go: are the three new TestCheck rows and the widened ApprovalChecksSkippedWhileFiling row each grounded, and does the fixture cost-line text (`2 runs of two arras parts`) match the fixture parts' recipes?"
  - "Change description _lym/landing/summary.md: check its merge-danger door and blast radius against the new parts_reason key and the stricter checks on stored proposals, and its claims under Tests against the diff."
---

The diff adds two proposal checks with a new JSON key, and rewrites the raddle stencil's split rules and the orch approval text.
Round 1 should test the checks' correctness and their effect on proposals already in the store,
the consistency of the new stencil rules with the kept size rules and the spec,
and how far the diff covers each of the board entry's four items.
