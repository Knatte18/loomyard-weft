---
round: 2
ledger:
  - key: bare-shuttle-config-module-literal
    rounds: [1]
    status: resolved
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: session-read-error-hides-deciding-beat
    rounds: [1]
    status: resolved
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: long-tool-call-reads-not-driving
    rounds: [1]
    status: resolved
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: docs-say-beat-alone-decides-driving
    rounds: [1]
    status: resolved
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hook-write-timing-overstated
    rounds: [1]
    status: resolved
    class: consistency
    severity: LOW
    fix: mechanical
---
Round 1 raised five findings; round 2 reports all of them resolved and raises none.

- `bare-shuttle-config-module-literal` (F1): the config module, strand predicate and beat path now come from their named sources.
- `session-read-error-hides-deciding-beat` (F2): an accepted beat now answers before `Session` is read.
- `long-tool-call-reads-not-driving` (F3): settled by ruling arbiter-r1-b9e723, Option (a); the gap during a long tool call is documented, not closed.
- `docs-say-beat-alone-decides-driving` (F4): docs and the field name now say driver records.
- `hook-write-timing-overstated` (F5): the texts now name only writes both engines make.
