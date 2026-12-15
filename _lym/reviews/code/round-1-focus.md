---
round: 1
focus:
  - "internal/patternlint/lint.go and internal/pattern/headroom.go: does the headroom check now judge a parent-merge's combined growth against the hard cap (or a rebased base) instead of charging it to the task, and does a task whose own growth exceeds the line still fail?"
  - "internal/gatecli/failurereport.go, scopes_integration_test.go, internal/gateslot/tiers.go: does `lym gate test` now run the same base comparison as the verify gate, so the two cannot disagree on the same tree?"
  - "internal/loomcli/lintpattern.go and internal/loomshed/patternplan.go, plancontext.go: do all callers of the headroom lint pass the same base and agree on its semantics, with no call site left on the old behaviour?"
  - "internal/loomcli/lintfamily_integration_test.go and internal/pattern/headroom_test.go: do the new and edited tests still exercise the merge scenario (each side under the line, merged over the line, under the hard cap), and were any thresholds or assertions loosened?"
  - "docs, doc.go files, contracts/specs/loom-plan-checks-spec.md, PATTERN-gate-slot.md, gatefix stencil: do they match the new behaviour, and were the declared PATTERN changes actually landed? The decision record's Scope, Decisions and Acceptance criteria are empty, so judge scope against the Goal text."
---

Seed focus from the Goal in the decision record and the diff stat. The record has no Rulings section.
