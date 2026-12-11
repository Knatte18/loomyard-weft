---
round: 3
focus:
  - "Card 7 (_lym/plan/07-strandbroker-handler.md, Handler.facts) and card 6 (Worktree, Record, Decide): after the round-2 fix, settle whether any step on a broker request's path still reads a reed engine reed.json (Directory, LoadState) or lets a tent-writable file choose which strand Decide treats as the driver. Check card 6's Record and Worktree types, card 7's conversion of identity records, and the loom-resume admission rule against the overview's Shared Decisions on placement and relaunch targets."
  - "Card 8 (_lym/plan/08-loom-broker-runner.md, loomCLI.runBrokered): for loom-driver and loom-resume, read internal/loomcli/start.go, internal/loomcli/resume.go and internal/loomcli/ownercheck.go and settle whether the card's Intent runs every refusal the real verbs run before acting. This covers refuseRestart, the bootstrap lock, refuseOverUnfinishedMerge and the park marker. Also settle whether each refusal has a named input that reaches it, and whether the lock is released on every path."
---

Focus targets the two hunks changed by the round-2 fixes. The rest of the plan was settled in round 2.
