---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING F1 (internal/gatecli/doc.go at 1010 lines, past PATTERN-file-length's 1000-line cap, no ratchet entry), so the loop continues; F2 is a decision-class finding on a carried key and is no gate, and no finding was relabelled."
---

F1 is a gating PATTERN-file-length violation at BLOCKING and is never downgraded.
F2 maps to the round 1 key `no-recording-for-class-parametrized-matching`; its class is `decision`, so it blocks nothing and goes to the run's parent.
Round 2 has no `## Focus departures` section.
