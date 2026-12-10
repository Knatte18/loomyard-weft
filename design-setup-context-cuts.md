# Cut a run session setup context per the setup-context study

`setup-context-cuts` · Task · enhancement, shuttle, stencil, heddle, burler, claude · running · Code-Burler-Review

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
