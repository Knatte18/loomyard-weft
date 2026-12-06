---
round: 2
focus:
  - "internal/autonomyengine/module.go `dispatch`: does every forward, from a mailbox item and from a dobby line, carry the asker's task slug as its run and the original's topic, so a pair's teardown drops its unread forward and a newer notice supersedes an older one?"
  - "internal/autonomyengine/relay.go `relay`, `settleForwards` and `settleForward`, with `lastListedRunSlugs` in internal/beamcli/dobbyautonomy.go: does a failed run listing leave open forwards alone, is the listing taken once per tick, and does a message whose handling keeps failing leave the mailbox acknowledged and the tick record written?"
  - "internal/beamcli/dobbydeps_integration_test.go `TestHubDobbyDeps_PrimeTickEnsuresRelay`: after the change, does any test still assert that a beam's dobby starts no Slack relay, and is every loosened assertion backed by a measured cause?"
  - "internal/creelengine/fold.go and fallback.go: do the carried `Fallback` and `MarkedAt` fields survive a journal rotation or replay under a test, and does `MarkHeld` avoid one journal record per held id per tick?"
  - "contracts/stencils/autonomy/ kind and verdict fragments: read each kind fragment as filled into the operator and held verdict frames, and check no rule tells the orch to relay or to act on a level the quote no longer carries where the frame says otherwise."
  - "internal/creelcli/cli.go post command `Long` text: does the diff remove any line of help that no decision asks to remove?"
---

Round 1 left six gating design findings; this focus points at the sites where fixes land.
