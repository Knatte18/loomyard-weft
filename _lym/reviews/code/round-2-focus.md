---
round: 2
focus:
  - "internal/creelengine/slackpost.go and internal/slackengine/knockoffmention.go: is each operator post word (the operator marker and the knock-off, held, released, merge ready and split ready phrases) declared once, with every other site referring to that declaration, and does the import direction between the two packages stay acyclic?"
  - "internal/slackengine/knockoffmention.go knockOffHeader and the outbound mention at internal/slackengine/outbound.go: does an `[operator] severe halt <slug>:` post from a sender on an earlier text still notify the operator, and does creel's Slack-post slug reader still carry its slug?"
  - "internal/dobbyengine/state.go adoptLegacyKnockOffs: when a run record holds both the legacy `severe` key and the `knock_off` key, which memory wins, and does the doc comment and the state test state and pin that?"
  - "_lym/landing/summary.md `## Merge danger`: does the blast radius word cover the dobby's posts, the relay's mention, creel's slug reader, the digest's waits, the hub event kind and the orch's role text, and is the line one word?"
---

Focus is where to look, not a cap on severity.
