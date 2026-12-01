---
round: 2
focus:
  - "internal/farmserve/handoff.go, handOff, answerHandoff, awaitLock and server.drain: when two or more starts hand over while the server drains, does each one end up serving, joining the server that runs next, or exiting with a message, and is any of them left blocked with its pairing never joined? Check that any wait there is bounded in its wake rate and cancellable."
  - "internal/farmserve/handoff.go, server.drain with the scheduler's drain and grant: which locks are held while a lease refusal is sent to a caller's connection, and can one stalled caller block the handoff answer, the server's end path or a later handoff?"
  - "cmd/lym/daemonwakeups_test.go and pattern/PATTERN-daemon-wakeups.md: is every long-lived or unbounded wait of the farm server and listener, internal/farmserve/handoff.go included, declared there, and does each declaration match the code?"
  - "internal/gatecli/doc.go: do its statements about the start script, a farm server already running, and what a connection must prove before it is told anything match startScriptRun in internal/gatecli/pair.go, answerHandoff in internal/farmserve/handoff.go and the listener's bootstrap request handling?"
  - "internal/gatecli/pair.go, startScriptRun, and internal/gatecli/pair_integration_linux_test.go, requireInstalled: is every file name or path in the install directory that appears at more than one site taken from one named constant?"
  - "Tests in internal/farmserve, internal/gatecli and internal/farmlisten: which of these behaviours does a test fail on when broken: the handoff socket's owner-only mode; the start script running the kept previous server; trying the next candidate after an answer fails its check; fetching when the installed server prints another handshake version; a draining server refusing a same-version handoff; a bootstrap digest line with no newline; the probe running only after the lock is held; a handed pairing replacing the held token and candidates? Check too that each such test is not a duplicate of another's coverage."
---

The entries cover the areas where this round's changes are likely to land.
