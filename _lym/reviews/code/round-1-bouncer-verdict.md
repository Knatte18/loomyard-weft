---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING findings (F1 hand-written kernel-release recording, F2 no contract test for it), F2 also design class; F1 needs the run parent or operator to record on Septim or accept the rebuilt file."
---

Round 1 has 7 findings: 2 BLOCKING, 1 MEDIUM, 2 LOW and 2 NIT. The decision rule answers `CONTINUE` for any BLOCKING finding.

- F1 and F2 both cite PATTERN-test-stand-ins and stay at BLOCKING.
- F1 is class `decision`. The review says the fixer cannot make the recording, so the run's parent chooses: the operator records `/proc/sys/kernel/osrelease` on Septim, or the parent accepts the rebuilt file. Under either choice the `sources.yaml` entry must not claim a run that did not happen.
- No finding is relabelled.
- The review has no `## Focus departures` section, so there is none to ratify.
