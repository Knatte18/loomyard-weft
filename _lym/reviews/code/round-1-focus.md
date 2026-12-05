---
round: 1
focus:
  - "contracts/orchrole/role-autonomy.md, role-triage.md, role-slack.md: does any remaining text still tell the orch to post a released line or open it with `[operator]`? Grep the whole contracts/ tree and stencils, not only the changed files."
  - "contracts/orchrole/role-autonomy.md `Reaching Slack`: does the set of action lines (knock-off relay, held, split ready, merge ready) match the decision, and does the kept `[operator]` filter rule still read consistently with the full-stamped triage steps?"
  - "internal/creelengine/slackpost.go: removing `ReleasedPhrase` and its kind phrase. Is any other reference left (other packages, docs, tests)? Does a stray `[operator] released` post now yield a wrong or empty slug, and is that acceptable under the decision?"
  - "internal/creelengine/slackpost.go: the rewritten `slackKindPhrases` literal; check it follows the repository's Go style and formatting (`lym loom fmt`) and keeps the legacy knock-off phrase."
  - "Commit messages and change description: do their claims match the diff, including the statement that no released line reaches the relay?"
  - "Decision item that heddle `orch-rules` is removed once this lands: confirm the diff makes no out-of-scope change for it."
---

Small doc-and-constant change; the main risks are leftover instructions that still post a released line, and the slug parser's behavior for a released line.
