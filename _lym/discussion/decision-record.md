## Goal

```markdown
## What was seen

The study `docs/research/tokens/setup-context-2026-12-09/report.md` measured what a run session's setup context holds,
by source and role, and ranked the cuts by tokens saved per run in its section 6.
A run's sessions hold about 280k tokens of setup between them.

## The change (operator, 2026-12-09)

Make the cuts of section 6 that keep the one-tool-set rule and lie in lym's hands: ranks 2, 3, 4 and 6 to 12.

- Leave out rank 1 (deny the `Agent` tool) and rank 5 (deny `ListAgents`): both break the one-tool-set rule.
- Leave out rank 13: scribe's `SessionStart` hook is scribe's own, not lym's.
- Where the study marks a cut's mechanism as untested, such as a `permissions.deny` entry dropping an agent type from the listing (rank 3)
  or `includeGitInstructions: false` dropping the git status block (rank 9),
  check it in one launch before relying on it; a cut whose mechanism does not work is left out and named in the change description.
- Each cut's "what a role could lose" column names its risk.
  For ranks 2, 4 and 8, keep what the role needs to judge a finding or a constraint:
  rank 2 keeps the finding classes and a one-line list of the rubric's dimensions,
  and ranks 4 and 8 leave the reviewer and fixer carrying the PATTERN constraints.

Set the study's `status` and `outcome` to what landed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity NIT, open in rounds 2)
  - F3 (class decision, severity NIT, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-303c9b -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 1 at Code-Bouncer of run setup-context-cuts: Revert rank 9 as the review's option (b) says. Remove the IncludeGitInstructions field and its comment from settingsDoc in internal/shuttleengine/claudeengine/settings.go, the doc.go paragraph, and the key from testdata/settings-golden.json, and drop any test line that still asserts it. Then name rank 9 beside rank 3 as waiting on one launch, in _lym/landing/summary.md and in the outcome of docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md. The entry forbids relying on an unchecked mechanism, and no run agent can make the launch.
  Follow-up work outside the run, filed as the board note setup-context-cu-followup-303c9b (Check ranks 3 and 9 of the setup-context study in one launch).
<!-- /lym:ruling arbiter-r1-303c9b -->

<!-- lym:ruling arbiter-r1-3e965b -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 1 at Code-Bouncer of run setup-context-cuts: Accept the gap: rank 11 stays left out of this diff, because the nicknames text is a hub heddle entry, not repository code. The change description and the study's outcome already say so, and no fixer work is left.
  Follow-up work outside the run, filed as the board note setup-context-cu-followup-3e965b (Decide whether run worktrees drop the nicknames heddle entry).
<!-- /lym:ruling arbiter-r1-3e965b -->

<!-- lym:ruling arbiter-r1-19d61c -->
- Ruled by arbiter on 2026-12-10, on finding F6, at round 1 at Code-Bouncer of run setup-context-cuts: Keep the wider reach: the pointer form of pattern-directive-judge stays for every Bouncer judge. Each judge still reads PATTERN.md to weigh any entry a finding cites, and the Plan, Discussion and Code-Review reviewers keep the inlined overview, which is what the entry's rank 4 condition asks for. No fixer work is left.
<!-- /lym:ruling arbiter-r1-19d61c -->

<!-- lym:ruling arbiter-r2-91cd0f -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 2 at Code-Bouncer of run setup-context-cuts: Accept the gap: rank 11 stays out, as ruling arbiter-r1-3e965b says. The hub-side work is already filed as board note setup-context-cu-followup-3e965b, so there is no fixer work.
<!-- /lym:ruling arbiter-r2-91cd0f -->

<!-- lym:ruling arbiter-r2-09b6a9 -->
- Ruled by arbiter on 2026-12-10, on finding F3, at round 2 at Code-Bouncer of run setup-context-cuts: Keep the judge directive's pointer form for every Bouncer judge, as ruling arbiter-r1-19d61c says. Each judge still reads PATTERN.md for any entry a finding cites, so there is no fixer work.
<!-- /lym:ruling arbiter-r2-09b6a9 -->

<!-- lym:ruling parent-05bf24 -->
- Ruled by parent on 2026-12-10, on finding F2: accept the rank 11 gap as ruling arbiter-r1-3e965b does; the follow-up note carries it
<!-- /lym:ruling parent-05bf24 -->

<!-- lym:ruling parent-400dbc -->
- Ruled by parent on 2026-12-10, on finding F3: keep the pointer directive's reach over every Bouncer judge, as ruling arbiter-r1-19d61c does
<!-- /lym:ruling parent-400dbc -->
