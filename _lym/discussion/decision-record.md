## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

`card-gate-tier0-only` (`baec05fb5`) closed issue #394, but the issue's second symptom, the cost of reading a long target list, is not addressed.

## Idea

Cut what an agent reads when a gate run names a long list of targets, such as a summary line per package instead of every target.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Build (B): one shared renderer for gate lines that join every target

Decision: Do (B) as proposed: one shared renderer in gatecli prints a target list whole up to N targets and past N a per-directory summary plus the count, used by every gate stderr line that joins every target (narrowedSteps, farmattempt, the tierSite slot label, the test-files line, the budget line, the no-targets refusal). No change to logs or run records. Leave (A), the plan card's read rule, out of this task.

Rationale: The entry's Idea names gate run output; (A) changes webster's plan card read rule, another package, and goes to a board note of its own (narrower reading at full autonomy).

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
