## Goal

```markdown
## Seen

The board's sibling notice (`internal/boardengine/siblings.go`) reports two open tasks as siblings
when they wait on a common entry and share a module label such as `dobby`, `gate` or `farm`.
The `ly:board` skill tells the writer to chain such tasks with `lym board set-deps`,
so triage and the orch chain every new task behind every earlier one with the same label.
A label covers many packages, so tasks that change different files wait on each other:
on 2026-12-18 three runs worked while about thirty released tasks waited in chains,
one of them behind nine others.

## Design

- A task carries an optional `touches` field: the repository-relative paths, directories or files, its change is expected to touch.
  Paths, not Go packages, so the rule holds for a C# or any other hub.
  Triage fills it from the body and the code when it makes or releases a task; the orch may correct it.
- For a task whose run has started, the board takes the paths its task branch changed against its parent,
  and the targets its plan cards name once a plan exists, over the recorded estimate.
- The sibling notice reports a pair only when their paths overlap: one path equal to or under the other.
  When either task has no `touches` and no run, it falls back to the shared module label, and says so in the notice.
- A verb, such as `lym board deps audit`, lists each open task's `depends_on` links whose two ends share no path,
  so a writer can drop chains that no longer hold.
  It never removes a link itself.
- The `ly:board` skill's chaining rule and triage's stencil say: chain tasks the notice names on shared paths;
  a label-only notice is a prompt to fill `touches`, not to chain.

## Out of scope

Links a task needs because it builds on another's result stay, whatever paths they share; the audit marks only path-free links as candidates.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - draft-offer-line-says-module-label (class consistency, severity MEDIUM, open in rounds 1)
  - draft-offer-stencil-compares-touches-for-started-runs (class consistency, severity MEDIUM, open in rounds 1)
  - triage-spec-writes-outside-listing (class consistency, severity MEDIUM, open in rounds 1)
  - triage-waits-ignore-started-run-paths (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
