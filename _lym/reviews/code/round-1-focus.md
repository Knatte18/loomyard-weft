---
round: 1
focus:
  - "internal/gatecli/scope.go computeScope: does the card gate now run the repository-wide guard tests of its own tiers, including guards outside the packages the card touches, and does it fail cleanly when a guard is absent or a tier is empty?"
  - "internal/fslink/linkcalls_enforcement_test.go and the `//lym:only` marker: is the raw link-call guard moved so the card gate runs it, and does it still catch a raw `os.Symlink` in production code as `TestFslinkOnly_NoRawLinkCalls` did in cmd/lym?"
  - "internal/gatecli/cli.go, doc.go and internal/gateslot/template.yaml: do the help text, docs and template agree with the new scope behavior, with no stale claim left about landing-only guards?"
  - "contracts/stencils (weaver batch, webster implementer) and contracts/specs/loom-plan-spec.md: does the changed wording keep rules the board entry did not ask to change, and does it carry the plan-time check of prescribed names against the guards?"
  - "pattern/PATTERN-lym-files.md and pattern/PATTERN-test-speed.md: do the edits match what the diff's behavior change requires, and do any quoted timings or figures stay true after the change?"
  - "internal/gatecli/scopes_integration_test.go: do the changed tests still check what their names state, with no widened assertion and no duplicate coverage?"
---

Scope is the board entry in the decision record's `## Goal`; its other sections are empty.
