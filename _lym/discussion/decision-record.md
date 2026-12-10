## Goal

```markdown
## What was seen

After a compact, the orch session got the scribe plugin's `SessionStart:compact` hook text,
"Load the scribe:conversation skill now ... Load both.", as additional context.
The orch did not load the skills, and wrote long, padded text until the operator caught it (2026-12-10).
Context text asking for a load does not work.
What works is the imperative user turn every other lym agent gets from `SkillLoadMessage`
(`internal/shuttleengine/claudeengine/skillload.go`), sent and verified through `internal/shuttleengine/loadturn.go`.

## Fix

After every compact or clear of the orch session, whether `lym orch distill`, `lym orch refresh` or a cycle lym starts,
lym sends the orch the same skill-load turn other agents get.
It names the same skills the orch's launch names, from the same source, never a second list.
lym verifies the turn as it does for other agents: each skill loaded, and the reply `ok` followed by the skill names in order.
Cover a compact the operator starts by hand with `/compact` too, if lym can see it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-e5befa -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 1 at Code-Bouncer of run orch-skill-load-after-compact: Keep the code: the shared ClassifySkillLoad check (each skill loaded, one retry for missing) is how lym verifies every agent's load turn, so it meets the goal's 'as it does for other agents'; the \`ok\` reply is wording of the load message that no agent's check reads, and adding a reply-text check is outside this task.
<!-- /lym:ruling arbiter-r1-e5befa -->

<!-- lym:ruling parent-61f304 -->
- Ruled by parent on 2026-12-10, on finding F2: Accept: the shared per-skill check reads each Skill call and its result from the transcript, which proves the load more than the reply text would; no reply-text check
<!-- /lym:ruling parent-61f304 -->

<!-- lym:ruling arbiter-r2-9514a4 -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 2 at Code-Bouncer of run orch-skill-load-after-compact: Keep the code: the shared ClassifySkillLoad check (each skill loaded) is how lym verifies every agent's load turn, so it meets the goal's 'as it does for other agents', as rulings arbiter-r1-e5befa and parent-61f304 already state; a reply-text check is outside this task.
<!-- /lym:ruling arbiter-r2-9514a4 -->
