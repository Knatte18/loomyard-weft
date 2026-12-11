---
round: 2
ledger:
  - key: research-preamble-not-updated
    rounds: [1]
    status: resolved
  - key: forwardee-reply-refused
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: journal-failed-cut-keeps-appending
    rounds: [1]
    status: resolved
  - key: rotate-highwater-failure-skips-record
    rounds: [1]
    status: resolved
  - key: id-clash-refusal-no-way-forward
    rounds: [1]
    status: resolved
---
- `research-preamble-not-updated`: resolved in round 2. The preamble and the README entry now open with `open;` and name the three fixed faults.
- `forwardee-reply-refused`: the ruling arbiter-r1-213ce0 keeps the `sent.To` check in `internal/creelengine/receive.go`. It asks for a sentence in the Deliver doc comment and in doc.go saying that a reply from a forwardee is refused and that the forwardee posts anew, plus a crosshub_test.go row that forwards the message end to end. Round 2 found all three still missing. The finding stays open as scope/MEDIUM with a mechanical fix.
- `journal-failed-cut-keeps-appending`: resolved. `w.failed` stops every later write and day roll after a failed Truncate.
- `rotate-highwater-failure-skips-record`: resolved. A failed high-water write clears `w.day`, so the next append rotates again.
- `id-clash-refusal-no-way-forward`: resolved. The refusal now names a way forward and computes the retention in days.
