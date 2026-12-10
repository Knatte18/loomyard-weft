---
verdict: CONTINUE
rationale: "Round 2 F1 carries round-1 F7 (key describer-skips-root-driven-beams, open in round 1) at MEDIUM; relabelled scope to design because its own entry shows the diff makes code incorrect (dobbyParentRuns widening lets countLandings at internal/dobbyengine/tidy.go:219 count a driven root-driven beam's member landings into the driving self-driven beam's LandedSinceDescribe, and the fix says to stop that under either choice), so a gating MEDIUM on an earlier-open key keeps the loop open"
---

Round 2 carries one finding, F1 (MEDIUM, labelled `scope`), which explicitly carries round 1's F7.
F7 maps to the ledger key `describer-skips-root-driven-beams`, which the facts list among the keys open in an earlier round.

**Departure — F1 relabelled `scope` → `design`.**
The finding has two parts.
The first part is a real scope gap: no dobby rewrites a root-driven beam's change description, because `describes()` holds only for the dobby's own beam.
The second part is a correctness defect the diff introduced.
`dobbyParentRuns` now keeps every run whose driver is the dobby's worktree.
So when self-driven beam B drives root-driven beam R, `countLandings` (`internal/dobbyengine/tidy.go:219`) appends R's member landings to B's `LandedSinceDescribe`, and B's describer then rewrites B's description over work that merged into R.
The rubric defines `design` as "is incorrect".
The finding's own fix text requires the misattribution to stop under either choice; even choice A ("accept the gap as a follow-up") includes that fix.
The entry therefore shows the mislabel, and the relabel goes upward, never downward.

With F1 counted as gating at MEDIUM on an earlier-open key, the decision rule gives `CONTINUE`.

The other eleven round-1 keys are resolved: the round-2 review's `prior` block marks F1–F6 and F8–F12 resolved, with concrete answers for each.
One sub-bar wording slip is recorded in the F6 answer: the interrupted-entry notice can claim a restart that did not happen.
It is LOW and was not raised as a finding.

The review has no `## Focus departures` section, so there is nothing to ratify or reject.
No `PATTERN.md` entry is cited.

The author must still pick between F1's choice A (keep the describer to the dobby's own beam, and fix the misattribution by attributing each landing to the beam it landed into) and choice B (a describer per beam).
Under either choice, the stale second sentence in the `Two gaps` bullet of `_lym/landing/summary.md` must be dropped.
