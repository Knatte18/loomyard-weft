---
round: 1
focus:
  - "internal/shuttleengine/claudeengine (RecordStatusLine, statusLineCacheSpan): a call served from the cache records nothing. Which readers of the usage record, session ledger and sample logs (account picking, active-launch counting, pruning, status displays) depend on every status line event reaching lym, and do they still behave when event-driven readings inside the span are dropped?"
  - "internal/shuttleengine/claudeengine (statusLineCommand, Prepare, OpenLaunch, OperatorLaunch): the cache is keyed by launch id alone. Can one launch id be reused across a resume, relaunch or account change, so that a command prints another account's line or skips recording under the new account?"
  - "statusline.go cachedStatusLineCommand: does the shell command behave under every shell and platform Claude Code runs it in, for a payload with or without a trailing newline, an empty or truncated cache file, a failing printf or date, and a cache path that needs quoting? Does any path run lym after the payload has been consumed?"
  - "RecordStatusLine and removeStatusLineCache: is it right that a failed cache write replaces the status line with an error after the usage and ledger are already recorded? Can cache files outlive their launches with nothing to remove them?"
  - "_lym/landing/summary.md against the diff and commit messages: check each timing figure and improvement claim for before and after figures from the changed path, the claim that no production loop runs `lym gate status`, and the Merge danger door and blast radius against every package the diff touches."
  - "Scope against the board entry: settle whether each of its three asks (usage sampling cost, run state from kept records, the `lym gate status` loop) is met or soundly shown not to apply, and whether the docs describing the status line command and the machine-wide account directory all match the new behaviour."
---
