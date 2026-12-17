# State the few-broad-tests rule once, in shipped lym, for every reader

`test-rule-one-place` · Task · enhancement, stencil, darn, loom, burler, pattern · running · Code-Burler-Review

The rule that a repository keeps few broad tests, and that a new test function covers only behaviour no existing test covers, is written four times:
`pattern/PATTERN-test-speed.md`, `loom-block-plan-cards.md`, `loom-rubric-plan-review.md` and `loom-rubric-code-review.md`.
The darn writer reaches it only through the PATTERN index line, and `darn-fragment-bug-entry.md` asks for a new test with no word on extending an existing one.
The rule holds for every repository, so it belongs in shipped lym, not in loomyard's PATTERN.

Idea: one shipped stencil fragment holds the rule.
The plan cards, the plan review, the code review, the darn writer, the bug fragment and the burler fixer include it by reference, never restating it.
The bug fragment says a failing test goes into an existing test of that behaviour where one exists.
`PATTERN-test-speed.md` keeps only loomyard's own parts, such as tiers and `tiergate`, and points at the fragment.

Operator, 2026-12-17: the rule must stand in one place that every reader links to, never duplicated.