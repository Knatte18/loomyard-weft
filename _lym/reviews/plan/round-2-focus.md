---
round: 2
focus:
  - "Test support that starts lymfarm (_lym/plan/12-lymfarm-main.md and every card using its start helper): which package imports os/exec and builds ./cmd/lymfarm, and whether that meets the declared PATTERN-test-isolation text (lymbin's exemption covers the go build of ./cmd/lym and ./cmd/lymfarm, and starting a built lymfarm or its start script in an unprivileged user and mount namespace, ended at cleanup) and internal/testkit/enforcement_test.go."
  - "A lymfarm started by a test (_lym/plan/12-lymfarm-main.md, 13-farmlisten-listener.md, 16-gate-farm-pair.md): can it reach the controlling terminal of the pane the gate runs in, and does every row that expects an exit, a second serve exiting 3 included, reach it?"
  - "The dial loop in _lym/plan/11-farmserve-serve.md and the overview's redial Shared Decision: on every path, including a connection that ends right after its handshake, what bounds the time between two dial starts, and which test row reaches that bound?"
  - "Versions in _lym/plan/08-farmwire-messages.md and 16-gate-farm-pair.md: which version do Pairing, Handoff and Hello each carry, and does the decoder's behaviour on another version allow what D2 asks of a running server, with Pairing and Handoff frozen?"
  - "The pasted pair command in _lym/plan/16-gate-farm-pair.md: does its order of install, shortcut creation and run match D2, and do the refusals of farm pair each have a reaching row and leave no file behind?"
  - "The tests left in gatecli by _lym/plan/05-gaterun-guards.md and 06-gaterun-prebuild-stray.md: can each rewritten row compile against what gaterun exports and still assert what it names, and is each tier choice the lowest that fits without repeating an existing test?"
---

Each entry names a site and a question; none fixes a severity or an answer.
