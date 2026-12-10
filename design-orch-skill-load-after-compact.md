# Send the orch the skill-load turn after every compact

`orch-skill-load-after-compact` · Task · bug, orch, shuttle · starting · Worktree-Create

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
