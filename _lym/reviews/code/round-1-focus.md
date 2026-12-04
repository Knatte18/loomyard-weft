---
round: 1
focus:
  - "internal/gaterun/child.go, the `handle == nil` branch of `cmd.Cancel`: settle whether `proc.KillTree` with `PGID: pid` and a `StartTime` read after the fact is correct. Check the unread-`StartTime` error path, a pid already reaped and reused, a missing process group on Windows, and the double kill with `cmd.Process.Kill()` that follows."
  - "internal/proc/memorycap_test.go and internal/testcover/runner_test.go: the cap rises from 128 MB to 256 MB. Settle whether the within-cap and over-cap children still separate the capped and uncapped cases, so each test checks what its name states, and whether this loosens an existing check without a `Loosened-Check:` trailer."
  - "Commit 2bbabd401: the message states a mapped-data figure and a 16-CPU host. Settle whether the figures come with before and after measurements from the current code, and whether the changed path was reached."
  - "internal/farmserve/golang.go, doc.go, language_test.go and runner_integration_linux_test.go: settle whether dropping `GOTMPDIR` leaves any other farm consumer relying on it, such as a doc or spec that quotes it or a go command temp path outside the run directory, and whether the changed tests still pin the behaviour their names state."
  - "Scope against the decision record's Idea: settle whether the diff covers the four named failing tests, and whether a difference left unfixed becomes a skip that names it. Check that `_lym/landing/summary.md` carries both whole-run lists the record asks for, and that its claims match the diff."
  - "Test economy: settle whether any new or changed test duplicates an existing one, and whether the `GOTMPDIR` and cancel-race fixes have a test that would catch their break."
---

Seed focus drawn from the committed diff over the review range and the decision record's Goal.
