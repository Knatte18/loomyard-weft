---
round: 1
focus:
  - "No session starts in a tent: trace every start, resume, restart, revival and operator launch (shuttleengine, its engines, shuttleengines, claudecli, beamcli, websterengine) and settle whether any path can still wrap in tenter or hand out account or login stand-ins, and whether each behaves as it did with `shuttle.tenting` false."
  - "Retired key: settle whether a config of every layer that sets `shuttle.tenting`, to any value, loads and starts sessions, including through every config reader and writer besides shuttle's own load (template, config verbs, hub-wide layer), compared with how lym retires other keys."
  - "Over-deletion: compare the deletions against the protections `docs/research/llm-code-run-unconfined.md` says hold without a tent, and against what a non-tented session relied on (shared-account links, login renewal, credential directory moves, stored-line filtering, memory scope of panes, git freeze). Settle whether anything with a remaining caller or effect was dropped."
  - "Deletion bound in `internal/tenting` and beyond: settle whether anything this cut leaves unused remains (exported symbols, tented branches, seams, parameters, test helpers, go.mod entries), and whether anything removed from `internal/tenting` was more than the cut made unused."
  - "Stored pane lines and transcripts from an older build: check `internal/shuttleengine/revival.go` and every caller of it, and transcript lookup, for a wrapped line or a tented session's directory that is no longer handled, and whether tests still cover both."
  - "Leftover descriptions: search docs, PATTERN files, contracts, stencils, package docs, comments and error or help text for passages that still describe the removed part (tent budgets, policies and checks, account links, the tenting switch) as current, including hits that use other words than `tenting`. Research and benchmark records are excluded by the record."
  - "PATTERN entries rewritten or trimmed (tent-exits, agent-addressing, cli-cobra, daemon-wakeups, gate-farm, gitrepo-client-boundary, sole-parsers): settle whether each surviving rule is true of the new code, and whether the tests it names exist and hold it."
  - "Loosened checks: for the removed and narrowed tests listed in the commit trailers, settle whether any assertion covered behaviour that survives the cut, and whether any weakened test is missing from the trailers."
  - "creel judging every receiving strand untented: settle whether the rules for a sender still judged tented (network namespace) remain correct and consistent between code, refusal text, docs and PATTERN."
---

The range is large (about 240 files, mostly deletions), so the entries point at the boundaries of the cut: what still runs, what must still load, and what still describes or depends on the removed part.
