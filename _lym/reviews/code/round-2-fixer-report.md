---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The lead-in was changed as proposed, but the proposed sub-bullet listed only the make rights, so it still understated the write mask (bits 1 to 15), which also lets the area write, truncate, rename and remove there; it also ran past the line limit. The sub-bullet now names the removed ruleset's rights, then the make, write, truncate, rename and remove rights, on two lines."
---

# Round 2 fixer-report

## Changes

- **F1** (fixed differently), in `_lym/landing/summary.md`, under Design decisions, in the **Access by name only.** bullet:
  - the lead-in now reads "two derived rows grant more than lym's removed ruleset gave", as proposed;
  - the creel sub-bullet now reads "in the hub's creel socket directory the removed ruleset allowed only make-socket and remove-file;
    the area may now make, write, truncate, rename and remove any regular file, directory, symbolic link or fifo there;".
    The proposed wording named only the make rights, which the self-check's fix-proposal lens found still understated the rule's width;
  - the `/dev/ptmx` sub-bullet and the closing `CheckWrites` line are unchanged.
  - `lym loom validate-description` reports ok.
  - No repository file changed, so this round made no commit; the `_lym` record is the loop's to commit.
  - No test was added or changed, so none needed a red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM: the proposed sub-bullet listed only the make rights and left out write, truncate, rename and remove. Fixed with own change (folded into F1 above).
- fix-proposal, LOW: the sub-bullet ran past 120 characters. Fixed (split into two lines, each under the limit).
- fix-affected-set: no findings; no other file states the creel rule's width.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
The arbiter's earlier ruling, option (a) on round 1's F2, is what F1 carries; the change above states the rule's width as that ruling asks.
