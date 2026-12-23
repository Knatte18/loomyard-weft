---
round: 1
focus:
  - "tools/retro/retro.sh root list and HUB handling: the record asks for the transcript root of every account the hub lists, and the script globs `~/.claude-account[0-9]*` beside `~/.claude`. Compare that set with how the hub's accounts and known config directories are resolved (internal/shuttleengine/claudeengine) and with what tools/tokencount reads, and settle whether any session of a run can still be missed or wrongly included."
  - "tools/retro/retro.sh `transcript_files` and its caller: check the merge across roots for one session and its forks, including the newest-copy choice, the session-before-forks ordering and the behaviour under `set -euo pipefail` with unmatched globs, a missing root or an unreadable file."
  - "tools/retro/retro.sh exit status: settle whether the test on an empty sessions.jsonl matches `no named run has a transcript` in every case, and what the caller of the script does with the files written before the exit 1."
  - "Unknown cost through every consumer: follow a null `cost` and a missing usage record from usage.jsonl and sessions.jsonl into each table and median of tools/retro/figures.jq, and check that the outputs agree with the header comments and that nothing still reads an unpriced session as 0."
  - "Commit 5edcdbc6b replaces the per-record `git show` with one `xargs git show` piped to one jq: check it against the record's scope, and settle whether it reads the same records as before for no paths, many paths, unusual path names and a failing or malformed record."
  - "tools/retro/retro_integration_test.go: the test now sets `PROJECTS=` empty and relies on the default roots. Check which changed behaviours the fixtures actually exercise, among them an explicit colon-separated `PROJECTS`, a fork found under another root than its session, and the figures of an all-unpriced row."
  - "Fork ids and the documents that describe the output: check `shown_id` against what contracts/stencils/retro/retro-template-task.md now tells the reader, and whether the stencil, docs/overview.md and the Outcome lines in docs/research still agree with the script."
---

Seeded from the decision record and the diff `317a2bdc..HEAD` (two commits).
No finding has been judged; each entry is a question for round 1 to settle.
