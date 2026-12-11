---
round: 1
ledger:
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: forwardee-reply-refused
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: journal-failed-cut-keeps-appending
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: rotate-highwater-failure-skips-record
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: id-clash-refusal-no-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so it has no earlier ledger.

- `research-preamble-not-updated` (F1): the diff fixes three faults `docs/research/bug-hunt-sessions.md` filed, but its preamble and the `docs/research/README.md` index entry still say nothing acted on the study, against `PATTERN-research-preamble`. A text fix.
- `forwardee-reply-refused` (F2): the new `sent.To` check in `internal/creelengine/receive.go` refuses a reply from a strand the receiving hub forwarded the message to. The parent has to choose between documenting the gap and carrying the answered message's delivery target in the reply.
- `journal-failed-cut-keeps-appending` (F3): when the Truncate in `journal.go` writeLine fails, the writer keeps appending after the torn bytes. The fix changes the writer's contract so that every later write is refused.
- `rotate-highwater-failure-skips-record` (F4): a failed high-water write in rotate leaves `w.day` set, so the day file never gets its high-water record.
- `id-clash-refusal-no-way-forward` (F5): the machine-inbound id clash refusal names no step that fits the relay, and it hard-codes "seven-day".
