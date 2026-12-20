---
round: 1
ledger:
    - key: bare-shuttle-config-module-literal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: session-read-error-hides-deciding-beat
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: long-tool-call-reads-not-driving
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: docs-say-beat-alone-decides-driving
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: hook-write-timing-overstated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so nothing carries forward.

- `bare-shuttle-config-module-literal` (F1): `childDriverRecords` in `internal/battencli/dobbyreads.go` passes a literal module name where a named source exists.
- `session-read-error-hides-deciding-beat` (F2): `lastSeen` in `internal/battenshed/innerrun_haltquiet.go` calls `Session` even when the beat alone decides, and returns its error.
- `long-tool-call-reads-not-driving` (F3): no hook writes while one tool call runs, so the records go stale during it. The parent's choice is open.
- `docs-say-beat-alone-decides-driving` (F4): docs and a field name outside the diff still name the beat as the only fact.
- `hook-write-timing-overstated` (F5): new docs and the change description overstate when the hooks write.
