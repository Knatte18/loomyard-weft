```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record to move or cut, and noted anything else I saw.

- **MEDIUM — D6, Bound:** the cross-reference is wrong. It cites "D10's verified-release rule", but releases are D9; D10 is docs. Fix: point to D9.
- **MEDIUM — `## Auto-mode assumptions`:** each bullet repeats a choice a Decision already states.
  - Shared farm user: D6.
  - Origin repository and a cap of 1: D4.
  - stdio relay: D5.
  - No fallback for keep-off: D7.
  - The reasons for these choices already sit in the support log's Q3, Q5–Q7 and Q2. Fix: shorten each bullet to the assumption plus its decision id, and drop the restated reasons, which are already in the ledger and in Rationale.
- **LOW — `## Constraints`, say it once:**
  - The first bullet (one scoper, tiers carry no row) repeats D7's Rationale.
  - The `PATTERN-daemon-wakeups` bullet repeats D8's "at most once a second".
  - The last bullet (hub-wide config set from the prime) repeats D3's last sentence.
  - Fix: keep each in one place. A Constraints bullet that only says a decision complies with a PATTERN adds nothing the plan writer acts on.
- **LOW — `## Open risks`, the `farm-pair-finds-machine-dest` line:** this is a hint about which record shape to read, not a question for the run's parent; that task is at Finalize and lands first. Fix: move it to `## Notes for the plan writer`.
- **LOW — `## Scope` In list:** it repeats D1–D10 almost one bullet each. Fix: trim it to the scope boundary, or keep it terse, since the Decisions carry the detail.
- **LOW — D8, last sentence:** "as the hub view decision record left for this work" is history, and the plan writer does not need it. Fix: cut the clause and keep the requirement.
- **LOW — `## Acceptance criteria`, D1 revoke:** a separate tier0 test for revoke is a test of one case. Fix: fold revoke into the broad farmkit criterion for D1/D3/D4, in the "each missing approval keeps the run off the peer" path.
- **LOW — D1, revoke sentence:** "ends its live leases' successors from starting" is hard to parse. Its own Bound says the same thing more clearly ("ends the link on the next lease, never a run already started"). Fix: keep one wording.

I made no further tool calls.
