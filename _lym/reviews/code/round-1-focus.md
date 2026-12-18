---
round: 1
focus:
  - "internal/gatecli/counters.go missingCapabilitySkip: settle whether each new alternative (`no systemd user manager`, `no uv-managed CPython`, `does not resolve on this machine`) matches the real skip text the tests print, by grepping the repo's t.Skip calls for each phrase; and whether any other host-capability skip reason in the repo is still unmatched, so the skip-reason selection is complete rather than a hand-kept list."
  - "Scope against the Goal: the record asks that a farm-peer finalize call runs the skipped tests on the local machine and the landing waits on both results, and asks for a Measure of added processes and tests read from `lym gate report`. Settle whether the diff changes only the matching regex plus docs, whether the rerun/wait path already exists and is exercised for these reasons, and whether any measurement is stated anywhere."
  - "internal/gatecli/counters_test.go: settle whether TestN (account/OAuth token skip) is asserted as excluded from wantToolSkips for the right reason, whether the test would fail if a new alternative were dropped from the regex, and whether the changed discovered/skipped/tests-run counts are consistent with the added events."
  - "Doc consistency: settle whether the farmdoc.go comment, the counters.go comment, the research study's outcome text and the README line agree with each other and with the code, including the claim that a passing farm call already ran most skipped tests locally, and whether the study frontmatter edit is allowed for a measurement report that says it is not kept current."
  - "Commit message and departures: settle whether the single commit's message matches what the diff does and whether the decision record's empty Scope, Decisions and Acceptance sections leave anything unchecked."
---

Seed focus from a short diff: one regex, its test, comments and two research-doc lines.
