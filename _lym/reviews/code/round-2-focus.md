---
round: 2
focus:
  - "internal/creelengine/reminder.go, injectLine and isBareSlashCommand: which texts reach a pane with no sender? Try one-token texts that open with a slash and join words by punctuation, U+200B or U+2800, and commands with leading or trailing space. Check that the comments there, the Inject and interrupt section of internal/creelengine/doc.go, the verb's help, docs/overview.md and _lym/landing/summary.md state the same rule the code applies."
  - "internal/shuttleengine/creelhooks.go, CreelTrustSentence: does the sentence every launched session gets describe a typed '[creel] inject #<id> from \"<sender>\": <text>' line correctly, including whether it takes a reply by id and how a sender of <shortname>:EXTERNAL is weighed? Does it agree with the orch role's text and keep its existing rules?"
  - "internal/slackcli/hook.go, promptHook: can its match against recent injects still match a line creel types, and can it keep the presence from switching when the operator types the same text? If the match or LogEntry.TypesInject in internal/creelengine/log.go was removed, check that no caller, help text, comment, test or docs/overview.md sentence still relies on it."
  - "internal/creelengine/verbs.go, Store.inject: what happens to an empty or whitespace-only text inject, and does a command inject with an empty text still pass?"
  - "internal/creelcli/smoke_tmux_test.go, TestSmokeCreelFakeProviderPane: does its assertion still prove that the program in the pane read the text after its sender, or can the terminal's own echo satisfy it?"
---
