---
verdict: CONTINUE
rationale: "The one round-2 finding, F1 (design, MEDIUM, not relabelled), maps to the key throttle-slot-lock-ignores-priority-and-weighing, which was open in round 1, so it blocks convergence."
---

Round 2 carries one finding and no BLOCKING one.

F1 says the statement the rulings asked for is missing from the `holdThrottleSlot` doc comment in `internal/gatecli/farmthrottle.go` and from the throttle section of `docs/gate-farm.md`.
The statement is that, under a throttle, this machine's runs reach the farm in slot-lock order rather than by priority, and that the farm weighing does not count runs waiting on the lock.
The entry asks for text only and keeps the code.
The class stays `design`, because the entry says a change the rulings asked for was not made, and that falls under the rubric's definition of `design`.

The key was open in round 1 and is unchanged in this respect, so the decision rule gives `CONTINUE`.
The review's own `verdict: APPROVED` does not count as a convergence signal.

The review has no `## Focus departures` section, and F1 cites no `PATTERN.md` entry.
The other eight keys from round 1 are reported resolved.
