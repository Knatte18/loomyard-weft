---
round: 1
focus:
  - "The record's Goal expects an injected line to carry its sender and trust stamp, as mail does. `injectLine` (internal/creelengine/reminder.go) renders the sender only. Settle whether any inject can reach a pane from a sender that mail would stamp (another hub, another machine, or a caller from another hub that resolves to EXTERNAL), and whether the sender alone then meets the Goal."
  - "Text injects now open with `[creel]`, which `CreelTrustSentence` (internal/shuttleengine/creelhooks.go) speaks about. Settle how a receiver of each role, not only an orch, weighs such a line from EXTERNAL, a program, a parent, an orch or itself, and whether that sentence, contracts/orchrole/orch-role.md and the other role stencils agree with the new line."
  - "Find every code path that relied on an inject being typed as its raw text or lacking the `[creel]` opening. Check the Slack presence hook (internal/slackcli/hook.go and its help text), the orch watcher and usage-limit steps, the tender revive line, delivery verification of the typed line, and any consumer that matches the submitted prompt."
  - "`isBareSlashCommand` decides which texts are typed with no sender. Settle which callers inject slash commands or other command forms, with or without arguments and for each provider, whether any of them stops running under the prefix, and whether an EXTERNAL caller can use the unprefixed path to do harm."
  - "The line adds a prefix to the inject text. Settle whether any length or content limit on inject text still holds for the typed line."
  - "Check that the package doc, the `inject` help in internal/creelcli/cli.go, docs/overview.md, the sandbox suite and the orch role contract describe the same behaviour as the code, including the bare slash command exception."
---

The decision record holds only the imported issue as its Goal; Scope, Decisions and Acceptance criteria are empty, so the Goal is the whole answer key.
The diff is one commit that changes what the delivery worker types for a text inject.
