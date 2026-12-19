---
round: 3
focus:
  - "Reedengine tier2 cards 7 to 10 (card 10 is _lym/plan/10-reedengine-server-flow.md): for each top-level test sent to a parallel subtest of a family test, read its body and helpers: does it set process-global state, such as a package variable, a process-wide cache or the environment? One helper to trace is setTmuxVersionProbeForTest (internal/reedengine tmuxfloor_helper_test.go:10-23), which assigns tmuxVersionProbe and resets the floor cache that every boot reads. D5 of the decision record says where such a subtest goes; does each destination follow it, and does the serial companion's doc comment the card prescribes match what runs there?"
  - "Card 11 (_lym/plan/11-reedengine-redundancy-cut.md), Intent steps 3 and 4: after all cards, is every tier0 test function left in internal/reedengine of a kind the acceptance criterion admits, including tests that drive no fake tmux (for example those in config_test.go and state_test.go)? Check any test the card keeps, moves or deletes against its //testtiming:keep marker and against the decision record's entries."
---
Both entries cover text whose fix has not yet had a fresh review.
