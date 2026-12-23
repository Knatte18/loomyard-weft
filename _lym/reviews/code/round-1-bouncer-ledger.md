---
round: 1
ledger:
    - key: research-outcome-lacks-slug
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: missing-root-cause-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: run-cost-drops-session-without-usage-record
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stencil-silent-on-duplicate-transcript-copies
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unrequested-usage-record-read-rewrite
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
---
Round 1 judged the change that makes `tools/retro/retro.sh` read every account's transcripts.
The review found that it does what the board entry asks, and raised five findings, all open.

- The study's outcome line (report and `docs/research/README.md` index) names no slug for the acted-on proposal.
- No commit of the range carries a `Root-Cause:` trailer.
- The Runs table's cost in `tools/retro/figures.jq` omits a main session with no usage record, with no unpriced mark.
- The retro task stencil does not say which copy to read when several accounts hold one transcript.
- The usage-record read in `retro.sh` was rewritten without the entry asking; whether a test cost baseline forced it is unverified.
