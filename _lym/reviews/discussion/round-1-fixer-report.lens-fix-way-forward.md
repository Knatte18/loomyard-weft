```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward, step, row and test this fix introduced can be carried out from the state it names and leads somewhere.

**Finding 1 — MEDIUM**
- **Changed text:** the new D7 sentence in `_lym/discussion/decision-record.md`: "The before and after calls run on the same host, and the change description names any `gatecli` test either call skipped."
- **Summary:** the record names no source for the names of the tests a measuring call skipped. The verb D7 already relies on gives counts, not names, so the writer may have no allowed way to carry out this step.
- **Evidence:**
  - `lym gate report --help` says "calls gives each gate call's test counts, oldest first". It lists no per-test skip names.
  - `internal/gatecli/report_test.go:147` decodes a `skipped` count, an int, from that report.
  - `lym gate --help` lists no verb that shows a run's log or its skipped tests.
  - The run is barred from reading lym's record files such as `.lym/gate/runs/*.json` in place of a verb.
- **Unverified:** whether the `lym gate test` output prints the names of skipped tests. `internal/gatecli/closing.go:161` formats a skipped count as "%d tests", and I did not read whether names follow it.
- **Possible fix:** have the step state the skipped count from `lym gate report`'s `calls` entry, or name the gate output line the names come from.

The other new ways forward can be carried out:
- **D7 merge-base read:** `git show` of each test file at the landing's merge base works.
- **D2 rule for an unheld case:** the step stays and the note waits on the `farmcore` row. Nothing is deleted that a row doesn't hold, so it makes progress.
- **New `TestFarmPair` assertion:** the `ssh://alice@127.0.0.1:1` case reaches `resolveSSHTarget`'s refusal at `farmssh.go:147`, whose text names both `alice` and `lymfarm`. The existing `isolatedSSH` path entry supports it.
- **Peer-link and own-user merge:** the skips sit inside the own-user subtest, which `t.Skip` inside a subtest allows.
- **Scripted-table drop rule:** each path it names maps to rows that exist today.
- **D6 fold-card rule:** rows added as subtests count nothing under the count gate.
- **D6 hand-check scope:** every D5 deletion can be listed by hand.
- **D1 and Review: D7 criteria:** each can be checked against the landing's merge base.

No throwaway repositories were created.

Tool calls:
1. `lym gate report --help`, plus a grep for "skipped" in gatecli report code and gateslot: to see whether a verb reports skipped test names, which my context lacked.
2. `lym gate --help`: to look for a log or show verb that lists skipped tests, which my context lacked.
3. A grep of gatecli production code for printed "skipped" lines: to see whether gate output names skipped tests, which my context lacked.
