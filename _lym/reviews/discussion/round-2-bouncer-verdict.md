---
verdict: CONTINUE
rationale: "F11 (design, MEDIUM) reopens the key missing-farmcore-case-untested-while-note-waits, open since round 1: after D2's cut no kept test holds gatecli's rendering of the PeerUnlisted cause. F12 (design, LOW) alone would not block."
---

The latest round has no BLOCKING finding and two `design` findings.

F11 is MEDIUM and carries round 1's F3. It maps to `missing-farmcore-case-untested-while-note-waits`, which the facts list as open in an earlier round, so it gates.

F12 is LOW and carries round 1's F6, mapped to `fold-card-trips-test-count-gate`. It is below the gating threshold.

No finding was relabelled. The review has no `## Focus departures` section, so there is none to ratify or reject. No `PATTERN.md` entry is cited by either finding.
