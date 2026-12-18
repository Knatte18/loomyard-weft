---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed outcome text says the caller calls now run under the 30 s loaded cap, but the starts that assert a call ends at its cap still run at 3 s. The preamble and the index entry say the caller calls that end on the host's answer run under the 30 s cap; the rest of the proposal is carried out."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed bullet says the changed test was not run on this change. It ran in this round at tier 2 and passed (discovered 21, passed 21, failed 0), so the bullet instead names the test under the heavy-load check and says it has passed in a run of that test alone, not under such load."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `docs/research/neve-gate-parallelism-bench.md` preamble `outcome` and the study's `Outcome:` line in `docs/research/README.md`; `status` stays `open`.
- F2: the `Loosened-Check:` trailer, in the one commit of this round (`docs: fix F1, F2 — ...`).
- F3: `_lym/landing/summary.md`, the `## To check by hand` bullet.
- F4: `_lym/landing/summary.md`, "four starts" and "writer, Merriam and driver roles".
- F5: `_lym/landing/summary.md`, the idle-time bullet is deleted. A before figure would need a build of the parent tip.

No test was added or changed, so no red check applies.

Verification:

- `lym gate test --tier 2 ./internal/creelcli -- -run '^(TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker)$'`: passed, run on the tree before this round's edits, which touch no Go file.
- `lym gate test --guards`: passed, no test failed.
- `lym loom validate-description`: ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
