---
round: 3
focus:
  - "internal/orchengine/watcher.go, stepOutcome, case CreelExpired, with resentText in internal/orchengine/watcher_reload.go, typeReloadStep and recoverPending: does every path that sends or resends a role pointer state the away state as it is at the moment of that send, without adding it twice or changing other steps' stored text, and does a test in internal/orchengine/watcher_test.go fail if the expired-inject path sends the first send's text?"
  - "The texts saying what ends an orch's away (the Long text of the slack group and of backCmd in internal/slackcli/cli.go, the slack entry of docs/overview.md, and Known limits in _lym/landing/summary.md): do they agree with typedByOperator and typedInstruction in internal/slackcli/hook.go about a slash command typed in the orch's pane?"
---
