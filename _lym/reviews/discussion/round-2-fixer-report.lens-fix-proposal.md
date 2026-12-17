```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal of F13, the one finding fixed as proposed, for cases where it is wrong or breaks something elsewhere.

1 finding.

- **LOW**: `decision-record.md`, `## Open risks` (both bullets replaced by "None.").
  - **Summary:** the proposal deletes both risks but names only Q1 and Q7 as their twins in `support-log.md`, so two Turn 4 lines there now point at text that is gone.
  - **Evidence:** `support-log.md`, Turn 4, existing-paths 2 / board-scope 3: "fixed; the open risk now names the moved rules and the ratchet refusal, for the parent." Board-scope 1: "kept as an open risk for the parent, as the lens asks." Turn 4 is a history of the first draft, so this misleads a reader but changes no decision.

Challenged without finding a break:
- **A's new edge against the parallel claims:** "B, C, D and F then share no file and run in parallel once A lands" (D1 Rationale) and the matching auto-mode assumption still hold. D's and F's added edges are already met when A lands.
- **The two added entries differing on D, E and F:** the arbiter's entry gives them no further edge, and the parent's later entry gives them both. The table follows the later one, and the added edges change no order.
- **The deleted ratchet risk:** the edges put the split after both autonomy tasks, and the parent's entry says D, E and F "rebase onto their wiring.go changes".

Unverified: that `autonomy-two-levels` depends on `run-machinery-core` on the board. The changed text takes it from the arbiter's entry. My search returned nothing, which neither confirms nor disproves it.

Throwaway repositories created: none.

Tool calls:
- One grep for `autonomy-two-levels` under the path I guessed for the hub's board (`_board`), because my context holds that dependency only as the arbiter's statement. It printed nothing.
