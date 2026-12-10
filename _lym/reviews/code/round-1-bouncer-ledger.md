---
round: 1
ledger:
    - key: research-preamble-not-updated-for-acted-study
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1, first round.
One open key: the diff makes proposed changes 2 and 8 of `docs/research/llm-code-run-unconfined.md`, the GOTOOLCHAIN=local and -mod=readonly pins.
But the report's preamble `outcome` and its index entry in `docs/research/README.md` still say nothing has acted on the study, which breaks `PATTERN-research-preamble`.
The fix keeps `status: open` and rewrites both outcomes to open with `open;` and name changes 2 and 8 as made.
The rest of the review found the code complete across prebuild, sourcekey, green.go expandPackages, impactset and farmlisten, and found no other gating issue.
