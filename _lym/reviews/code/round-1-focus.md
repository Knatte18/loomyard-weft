---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/session.go, the two callers of holdsOnlyAPIErrorPrompt and the revive path named in the decision record: with the newer wording in the box, does every step the record asks for (readiness, clear, resend) now behave as it does for the older wording, or does another check on that path still read the prompt as a draft?"
  - "internal/shuttleengine/claudeengine/session.go, apiErrorRetryPrompts and holdsOnlyAPIErrorPrompt: is the match still limited to a box holding exactly one known wording, so that no draft a person typed is read as Claude Code's own prompt?"
  - "internal/shuttleengine/claudeengine/session_test.go: do the added cases exercise the newer wording through both functions that consult the matcher, and would each fail without the change?"
  - "The comments on apiErrorRetryPrompts and holdsOnlyAPIErrorPrompt: do they follow the repository's comment convention and say only what the code and the record support?"
  - "Commit f6eab64e3 message and its Root-Cause trailer: do they agree with the diff and with the cause the decision record gives?"
---

The diff is one commit touching the matcher and its tests. A search of the tree outside `_lym` and `.lym` for the matcher's names and the two wordings found hits only in these two files.
