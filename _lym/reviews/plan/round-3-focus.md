---
round: 3
focus:
  - "The farm's dial pass (_lym/plan/11-farmserve-serve.md and the redial Shared Decision in _lym/plan/00-overview.md): for each way a candidate can end (refused dial, failed proof, silence timeout, end of stream during the handshake, loss after a completed handshake), is it stated whether later candidates are still dialled and what wait follows, do card and overview agree, and does a named test reach each rule under PATTERN-daemon-wakeups?"
  - "runTier in internal/gatecli (_lym/plan/06-gaterun-prebuild-stray.md and 07-gatecli-executor-seam.md): after all cards, does every function left in gatecli, runTier included, have a production caller or live in a test file under PATTERN-test-only-code, and do the two cards' Edit lists, Intent, ImpactSummary and tests agree on which paths go through the executor?"
  - "farmwire's Mux (_lym/plan/09-farmwire-conn.md and the cards that serve or hold the connection): does each exported function the cards add, Register included, get a production caller in this plan or a stated, admissible exception under PATTERN-test-only-code, and is any exception licensed by _lym/discussion/decision-record.md and accepted by the guard's own rule for its list?"
---

Each entry covers text the next fix is expected to change.
