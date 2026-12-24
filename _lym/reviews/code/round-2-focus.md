---
round: 2
focus:
  - "Test stand-ins for Claude Code transcript entries, in internal/shuttleengine/claudeengine/promptorigin_test.go, internal/slackcli/hook_test.go and any kit under internal/testkit/: under PATTERN-test-stand-ins, is every entry recorded from the real thing with its source named beside it, is there one stand-in for the boundary held by a contract test, and does no recording carry message text, a cwd or other private content of the operator?"
  - "A halt of class operator-step, in internal/dobbyengine/knockoff.go, internal/relayengine and internal/orchroute/runpost.go: on every path, including a hand-back sent straight to the orch and a relay record that does not read or write, does the operator get exactly one user note, and is any new lock or call order sound?"
  - "A run waiting at Sampler-Session, in internal/dobbyengine and internal/beamcli/dobbydeps.go: is one user note filed and later closed, also across a dobby restart, a failed state write and a run that leaves the listing, for every dobby?"
  - "The away state with an undecided prompt, in internal/slackengine/away.go, internal/slackengine/inbound.go, internal/slackcli/records.go and internal/slackcli/hook.go: after a Slack message, command or click made during an undecided turn, and after a prompt from a process outside the orch's pane, does the operator's presence come out right and is the reply to Slack still posted?"
  - "Operator-facing text and comments about what reaches Slack, in internal/dobbyengine (template.yaml, autonomyfold.go, config.go, keynames.go, orchsilence.go), internal/stopclass/stopclass.go and docs/overview.md: does each statement match what the code now posts and files, including the time the post for a down orch names?"
---

The entries cover the places the diff is most likely to change next: the test recordings, the two paths that add or move user notes, the away state and the wording about posting.
