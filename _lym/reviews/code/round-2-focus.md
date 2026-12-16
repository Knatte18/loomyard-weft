---
round: 2
focus:
  - "The study `docs/research/area-trial-lyt-steps-4-7.md` reports a config write blocked on the records push lock, and this change acts on it. Settle whether the study's yaml preamble outcome and its index entry in `docs/research/README.md` both record that, agree with each other and with what the code does, and keep the status right while other findings of the study stay unacted on (PATTERN-research-preamble)."
  - "In `internal/configcli/configcli_integration_test.go`, the helper `assertBoardCommitUnpushed` is meant to pin that a hub-wide config write commits without pushing inline. Settle whether its two callers can pass without checking anything, for instance when the fixture's Bolt checkout has no upstream."
---
