---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

All three findings share files, so they form one group and one commit, `9f39c8de0`; a later commit `a536c24a0` splits one over-long line the self-check found.

- **F1, option (a):** step 6 now reads `green for a post relayed by the autonomy module; a direct post to lyt's orch was not run`
  in the results table row of `docs/research/area-trial-lyt-steps-4-7.md`.
  The heading is `## Step 6: creel, green for a relayed post`, and its first bullet adds that a direct post to `lyt`'s orch was not run.
  The index entry's outcome line in `docs/research/README.md` and the creel bullet of `_lym/landing/summary.md` carry the same verdict.
  `docs/research/area-trial-lyt.md` is untouched.
- **F2:** a bullet in the report's `## Setup` list says the precondition was not shown to hold:
  a tented agent's gate call is no longer refused as a nested start, but no tented local tier was seen running a test,
  since the one call failed in setup on `services/api/services/api: directory not found`.
  The step 4 paragraph and the last finding are as they were.
- **F3:** the creel bullet of `_lym/landing/summary.md` now says the post to the parent went to `lyt:AUTONOMY`, which relayed the orch's answer,
  and that the post to the loomyard hub's orch was accepted and came back undelivered from `lyt:CREEL`.
  `lym loom validate-description` answered ok after the last edit.

Gate: `lym gate test --guards` passed (270 of 270 tier0 guard tests, 2 of 2 tier1 guard tests); the diff scope held no Go package.
`lym loom lint-comments` answered ok before each commit.
The summary file under `_lym` is edited but not committed, as the round's rules require.
No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness, LOW: the new Setup bullet had a line over 120 characters; fixed in `a536c24a0` by breaking before "since".
- fix-code-consistency: no findings.
- fix-proposal, LOW: the same over-long line; merged with the finding above and fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
