---
round: 1
focus:
  - "internal/reportengine/fixers.go: `ComputeSlugFixers` dedupes a fixer kept at several refs by strand; check the dedupe key and that records from archive tags and the in-flight records branch never double-count or drop an episode."
  - "internal/reportengine/fixers.go: the refactor that makes `ComputeFixers` share the records reader; check `lym report`'s existing fixer output is unchanged and failure paths (missing ref, unreadable record, empty repo) are handled, not swallowed."
  - "internal/gatecli/report.go: the fixer rows after the gate rows; check behavior outside a hub, for slugs with no fixer records, and the row-to-slug matching against the reported gate runs."
  - "Scope against the board entry: the entry says `lym gate report` shows fixer time, hand-backs and timeouts beside each gate run; check the diff delivers time, hand-backs and timeouts, and that the docs (docs/overview.md, doc.go files) match the behavior."
  - "Tests in report_test.go and fixers_test.go: check against the test-economy rules for duplicated coverage, tautological expected values and per-helper tests."
---

Seed focus for round 1, from the diff stat, the commit message and the decision record's board entry.
