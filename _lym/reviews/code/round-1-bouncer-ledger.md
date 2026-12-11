---
round: 1
ledger:
    - key: research-preamble-outcome-not-updated
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: restart-comment-overstates-not-kept
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first round. The code change, which moves `w.cursor = next` to after the `readingChanged` save in watcher.go, was judged correct on every focus path.
Two findings are open:

- research-preamble-outcome-not-updated (F1): the outcome in the preamble of docs/research/bug-hunt-sessions.md (lines 8-11) and the matching `Outcome:` line in docs/research/README.md:65 do not list orch-usage-limit-lost-on-save as fixed. PATTERN-research-preamble requires both to change in the same change. This finding is BLOCKING.
- restart-comment-overstates-not-kept (F2): the comment at internal/orchengine/watcher.go:360 says that no part of the tick's state is kept, but the failed-restart path in restartOnTurnEnd saves it with WatcherExit (restart.go:87-88). This finding is LOW.
