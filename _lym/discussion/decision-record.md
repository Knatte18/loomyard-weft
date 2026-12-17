## Goal

```markdown
## Problem

A row's stencil hands its agent the absolute paths of its output files once, at the start of the session.
An agent that cycles its context carries those paths in its own handoff,
where it may shorten them to relative paths;
a later session in another directory then writes the file in the wrong place.
lym knows each output path; the agent should never have to remember one.

## Change

- A `lym loom` verb prints the current row's output files as absolute paths, by name,
  for the run of the worktree the caller stands in, from any directory inside it.
- Every stencil that names an output path tells the agent to get it from that verb right before it writes,
  and never to copy an output path into a handoff or note.
- The stencil an agent follows to write its own handoff says output paths stay out of it, and names the verb instead.
- The darn writer's change description is the first case;
  every row whose agent writes an output file follows the same rule.

## Tests

Extend the existing loomcli verb tests with the new verb in a hub whose anchor is a subdirectory,
and the stencil tests that check stencil text; no new test file.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - prompt-path-overwritten-by-relaunch (class design, severity MEDIUM, open in rounds 1)
  - resumed-driver-gets-launch-report-path (class design, severity MEDIUM, open in rounds 1)
  - webster-fork-gets-master-output-files (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
