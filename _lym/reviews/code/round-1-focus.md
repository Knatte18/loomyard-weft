---
round: 1
focus:
  - "internal/testkit/execkit and internal/testcover/spawnscan.go: does the new counted process start cover every way a test starts a process outside git and tmux (exec.Command, CommandContext, re-exec), and does the scan agree with what the helper counts?"
  - "internal/testkit/pollkit: does the counted wait helper cover timer waits inside select and channel receives, and do the existing polls moved onto it keep their timeout and interval behaviour?"
  - "Converted test files across cmd/lym, internal/reedcli, internal/proc, internal/viewcli: does any remaining raw exec.Command or time.After/time.Sleep poll stay uncounted, and did any conversion change what a test asserts or its environment, stdin or cancellation handling?"
  - "Ratchet baselines: were the raised package counts raised through the ratchet's stated step, and do they match the newly counted operations rather than a loosened margin?"
  - "internal/testkit/costkit/costkit.go and internal/testkit/doc.go and pattern/PATTERN-test-speed.md: do the package doc and pattern text still state a gap that is now closed, and do they agree with the code?"
  - "New tests in execkit and pollkit and their testmain files: do they check what they say, and are they economical against the repository's test-speed rules?"
  - "Commit messages and departures: does each departure from the Goal's Work list appear in the commit message, and does anything land outside the stated scope (production code starting processes stays out of reach)?"
---

Seed focus drawn from the decision record's Goal and the diff stat; the record has no Scope or Rulings sections.
