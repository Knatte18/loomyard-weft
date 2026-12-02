---
round: 3
focus:
  - "PATTERN.md `PATTERN-github-auth` bullet and `pattern/PATTERN-github-auth.md`: does the verb list name `lym beam ready` under `beam.pull_request: review` as a verb that opens, reopens or edits a pull request, with `lym beam pr` and `lym beam ready` never merging? Settle it against `openForReview`, `prOpen` and `prUpdate` in internal/beamcli/land.go, which call `API.Create`, push and `API.Edit`."
  - "Any test behind the `(test)` marker of `PATTERN-github-auth`: does it list the packages or verbs allowed to call `pullrequest.API.Create`, and does the beamcli ready path pass it?"
---
