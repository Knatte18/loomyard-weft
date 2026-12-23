---
round: 2
focus:
  - "Away state in resume pointers: follow the pointer stored as PendingResume by startClearing, the compact phase and startAutoReload (internal/orchengine/watcher.go, watcher_compact.go, watcher_reload.go) through typeReloadStep, ResumeContext (resumecontext.go), the ResumeMark and hookDelivered. Does the state the orch is told match the state at delivery, is the pointer delivered exactly once when the state changes in between, and do the tests exercise that change?"
  - "Binding a Slack answer to its turn: in replyHook (internal/slackcli/hook.go) and slackengine.MarkAnswered, check a turn with no final text, a failed post, a failed MarkAnswered and a turn cut by an API error. Can a later turn's reply still reach Slack as the answer, and do the hook log texts and tests in hook_test.go say what the code does?"
  - "Away with the slack button on: in (*slackCLI).away (internal/slackcli/cli.go), check which state and notices result when the relay cannot start or make its first creel read, what a repeated `lym slack away` does, and whether the awayCmd help and the cli_test.go assertions agree with that behaviour."
  - "Tmux recordings under internal/testkit/tmuxrec/testdata (session-ends.json, session-not-started.json, session-paste.json, session-start-stop.json): were they recorded from real tmux as pattern/PATTERN-test-stand-ins.md requires, and does _lym/landing/summary.md, its `## To check by hand` section and blast radius included, match what was run and what the diff touches?"
---

The entries cover the places where the next fix round changes behaviour or records.
