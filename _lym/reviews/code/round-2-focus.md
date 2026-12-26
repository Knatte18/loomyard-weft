---
round: 2
focus:
  - "internal/dobbyengine/pushsummary.go, `summarisePushes` and `owedLine`: the Goal says a question, a halt and a refused push still reach the orch at once. Does a wake of the machine delay the report of a standing refused push, and do the comments, internal/dobbyengine/doc.go and internal/fabricengine/template.yaml say what the code does?"
  - "internal/dobbyengine/pushsummary.go, the wake condition on the push summary: with sleeps that follow each other closer than the threshold, how long in awake time can an owed push stay unreported, and does that agree with the Goal and with the stated behaviour?"
  - "internal/relayengine/wait.go, `answeredQuestionOf`, `batchHeldNotice` and `Tick`: when the hand-on of a question fails and is retried, can a held-turn notice of the asker be mailed ahead of the question? Compare with what internal/relayengine/doc.go and docs/overview.md say."
  - "internal/pauserecord/sleep.go, `WokeWithin` and its callers: how does it treat a recorded sleep that ends after `now`, as after a wall clock that ran ahead is set back?"
  - "internal/loomcli/pusher.go, `pushTimingOf`, and `wokeRecently` in internal/loomcli/landingnotice.go: do the warnings logged for an unreadable fabric config or threshold describe what each caller then does?"
  - "The comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter` in internal/fabricengine/config.go and on `State.Sleeps` in internal/dobbyengine/state.go: do they match how the diff (`git diff 9c90aafd953f59fceda1cd769913c8cd905fde76..HEAD`) now uses those values?"
---

The entries cover the places where the round-2 review can settle whether the wake handling matches the Goal and whether the text beside it matches the code.
