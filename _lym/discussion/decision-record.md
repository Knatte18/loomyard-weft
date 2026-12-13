## Goal

```markdown
## Seen

At autonomy `full` a triage line asks the orch to bundle notes into draft tasks and release none,
since each comes back as the autonomy module's draft offer (`internal/dobbyengine/triage.go`).
The offer goes out only once no waiting offer has changed for `offerQuietWindow` (10 minutes), capped at three windows
(`internal/autonomyengine/release.go`).
At `full` the `release-draft` row gives the release to the orch anyway, so the second step only delays it:
on 2026-12-13 four triaged drafts sat unreleased until the operator asked why.

## Idea

Where the `release-draft` row gives the orch the release at the worktree's level,
the triage line asks the orch to release each task it makes in the same step,
after setting the waits the draft offer would name: each open task that shares a module label with it and runs or stands released,
and each other draft from the same line that shares one.
The line names those waits, as the draft offer does today, so the orch need not work them out.
The draft offer still covers drafts made outside triage, and every level where the row reads `operator`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - triage-agent-drafts-still-wait-at-full (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6f8c54 -->
- Ruled by arbiter on 2026-12-13, on finding F1, at round 1 at Code-Bouncer of run triage-release-at-full: In scope, choice (b): where orchReleases answers true for the agent's listing, settleTriageAgent sends its \`[dobby triage-agent]\` line to the orch at once, never batched. The line names each task the agent made with its waits, computed as a triage line's are, and asks the orch to release each one in the same step under role-triage.md's same-step rules. An escalated agent's hand-on line carries the same ask for the tasks the agent made. Change step 5 of contracts/stencils/beam/beam-template-triage-agent.md, and role-triage.md's sentence that the agent's drafts come back as the draft offer, to match. Wherever orchReleases answers false, the agent's drafts keep the draft offer.
<!-- /lym:ruling arbiter-r1-6f8c54 -->
