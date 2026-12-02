---
round: 1
focus:
  - "Constraints and D2/D3: each claim about tool or code behavior states its observed result and pin. Check 'modules reconcile in name order', 'a header-only file is a present base', 'an older build loads tapestry from template defaults', and the `yamlengine.MoveKeys` semantics (null dropped, new path wins)."
  - "D2, D3, D5 attack surface: the cross-module pass, the file removal, the hub stub and the in-memory move each state what they can skip or let through and what bounds it. Check what the pass does to a value at an old path whose new path holds a different value, and what bounds the file removal."
  - "Open risks and Constraints: whether the ordering against `config-version-skew` and the older-build settings-block failure leave a fact for Plan to find out, or are only a question for the parent. Settle which class applies."
  - "Acceptance criteria: each names its tier and the behavior it pins, and the set stays few and broad. Check the walk test, the `configreg` test and the `configengine` case for narrow cases that one broad test could hold."
  - "Decisions D4 and D5: whether any step has the run write a hub-wide config module, edit this task's own board entry, or file or promote a task. Separate what code does at runtime in the walk from what the run itself writes."
  - "Support log against the record: every Decision or Constraint the lens review added carries its requirement in `decision-record.md`, and what remains in the support log is only deliberation."
---

Seed pass: the record is a refactor with no `bug` label, so the bug-entry bullet is not in focus.
Items not promoted: a missing "Notes for the plan writer", missing rejected alternatives in the record, and call-site enumeration, all on the `Do not flag` list.
